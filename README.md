🎯 Goal:
 Set up Prometheus + Grafana + Alertmanager on EKS (private subnets) with
Ingress + TLS


Email alerts (Gmail) for pod/node/resource issues


I’ll go from the very beginning in order, including the exact bits we used.

1. Prerequisites
EKS cluster up and running


kubectl configured:

 aws eks update-kubeconfig --name <your-cluster-name> --region <region>


NGINX Ingress Controller already installed (you used it for Jenkins)


cert-manager + ClusterIssuer (letsencrypt-prod) already configured


Your domain: *.svc.shrvnkummr.space



2. Create monitoring namespace
kubectl create namespace monitoring


3. Prometheus – RBAC + ServiceAccount
prometheus-clusterRole.yaml:
apiVersion: v1
kind: ServiceAccount
metadata:
  name: prometheus
  namespace: monitoring
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus
rules:
  - apiGroups: [""]
    resources:
      - nodes
      - nodes/proxy
      - services
      - endpoints
      - pods
    verbs: ["get", "list", "watch"]
  - apiGroups: ["extensions", "networking.k8s.io"]
    resources:
      - ingresses
    verbs: ["get", "list", "watch"]
  - nonResourceURLs: ["/metrics"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: prometheus
roleRef:
  kind: ClusterRole
  name: prometheus
  apiGroup: rbac.authorization.k8s.io
subjects:
  - kind: ServiceAccount
    name: prometheus
    namespace: monitoring

kubectl apply -f prometheus-clusterRole.yaml


4. Prometheus – ConfigMap
prometheus-config.yaml:
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-server-conf
  namespace: monitoring
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s

    # Send alerts to Alertmanager
    alerting:
      alertmanagers:
        - static_configs:
            - targets:
                - 'alertmanager.monitoring.svc.cluster.local:9093'

    # Load alert rules from this path
    rule_files:
      - /etc/prometheus/rules/*.yaml

    scrape_configs:
      - job_name: 'kubernetes-nodes'
        kubernetes_sd_configs:
          - role: node

      - job_name: 'kubernetes-pods'
        kubernetes_sd_configs:
          - role: pod

      # (optional later) kube-state-metrics
      # - job_name: 'kube-state-metrics'
      #   static_configs:
      #     - targets:
      #         - 'kube-state-metrics.kube-state-metrics.svc.cluster.local:8080'

kubectl apply -f prometheus-config.yaml


5. Prometheus – Deployment + Service
prometheus-deployment.yaml:
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus-deployment
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      serviceAccountName: prometheus
      containers:
        - name: prometheus
          image: prom/prometheus:v2.51.2
          args:
            - "--config.file=/etc/prometheus/prometheus.yml"
            - "--storage.tsdb.path=/prometheus/"
          ports:
            - containerPort: 9090
          volumeMounts:
            - name: prometheus-config-volume
              mountPath: /etc/prometheus/
            - name: prometheus-rules              # <-- for alert rules
              mountPath: /etc/prometheus/rules/
            - name: prometheus-storage-volume
              mountPath: /prometheus/
      volumes:
        - name: prometheus-config-volume
          configMap:
            name: prometheus-server-conf
        - name: prometheus-rules
          configMap:
            name: prometheus-rules          # (ConfigMap created later)
        - name: prometheus-storage-volume
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus-service
  namespace: monitoring
spec:
  type: NodePort
  ports:
    - port: 9090
      targetPort: 9090
      nodePort: 30090
  selector:
    app: prometheus

kubectl apply -f prometheus-deployment.yaml
kubectl get pods -n monitoring -l app=prometheus


6. Grafana – Deployment + Service
grafana-deployment.yaml:
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
        - name: grafana
          image: grafana/grafana:11.0.0
          ports:
            - containerPort: 3000
          env:
            - name: GF_SECURITY_ADMIN_USER
              value: admin
            - name: GF_SECURITY_ADMIN_PASSWORD
              value: admin
---
apiVersion: v1
kind: Service
metadata:
  name: grafana
  namespace: monitoring
spec:
  type: NodePort
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 30300
  selector:
    app: grafana

kubectl apply -f grafana-deployment.yaml
kubectl get pods -n monitoring -l app=grafana


7. Ingress for Grafana & Prometheus (via NGINX)
You followed same pattern as Jenkins Ingress; hosts:
grafana.svc.shrvnkummr.space


prometheus.svc.shrvnkummr.space


7.1 Grafana Ingress – grafana-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grafana-ingress
  namespace: monitoring
  annotations:
    kubernetes.io/ingress.class: "nginx"
    nginx.ingress.kubernetes.io/backend-protocol: "HTTP"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - grafana.svc.shrvnkummr.space
      secretName: grafana-tls
  rules:
    - host: grafana.svc.shrvnkummr.space
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: grafana
                port:
                  number: 3000

7.2 Prometheus Ingress – prometheus-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: prometheus-ingress
  namespace: monitoring
  annotations:
    kubernetes.io/ingress.class: "nginx"
    nginx.ingress.kubernetes.io/backend-protocol: "HTTP"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - prometheus.svc.shrvnkummr.space
      secretName: prometheus-tls
  rules:
    - host: prometheus.svc.shrvnkummr.space
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: prometheus-service
                port:
                  number: 9090

kubectl apply -f grafana-ingress.yaml
kubectl apply -f prometheus-ingress.yaml
kubectl get ingress -n monitoring


8. TLS with cert-manager (Let’s Encrypt)
You already created a ClusterIssuer like:
cert-manager.yaml:
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    email: your-email@domain.com
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            class: nginx

And then you added:
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod

to your ingresses, so cert-manager created TLS certs for:
grafana.svc.shrvnkummr.space


prometheus.svc.shrvnkummr.space


Result: Browser sees valid HTTPS ✅

9. Alertmanager – Email Setup (Gmail)
9.1 Generate Gmail App Password
You did:
Enabled 2-Step Verification on jinkateja2003@gmail.com


Went to: https://myaccount.google.com/apppasswords


Created an App Password for “Mail” → “Prometheus”


Got a 16-character password like abcd efgh ijkl mnop (no spaces).



9.2 Alertmanager ConfigMap
alertmanager-config.yaml:
apiVersion: v1
kind: ConfigMap
metadata:
  name: alertmanager-config
  namespace: monitoring
data:
  alertmanager.yml: |
    global:
      resolve_timeout: 5m
      smtp_smarthost: 'smtp.gmail.com:587'
      smtp_from: 'jinkateja2003@gmail.com'
      smtp_auth_username: 'jinkateja2003@gmail.com'
      smtp_auth_password: 'YOUR_APP_PASSWORD_NO_SPACES'
      smtp_require_tls: true

    route:
      receiver: 'email-alert'
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 3h

    receivers:
      - name: 'email-alert'
        email_configs:
          - to: 'jinkateja2003@gmail.com'
            send_resolved: true

kubectl apply -f alertmanager-config.yaml


9.3 Alertmanager Deployment + Service
alertmanager-deployment.yaml:
apiVersion: apps/v1
kind: Deployment
metadata:
  name: alertmanager
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: alertmanager
  template:
    metadata:
      labels:
        app: alertmanager
    spec:
      containers:
        - name: alertmanager
          image: prom/alertmanager:v0.27.0
          args:
            - "--config.file=/etc/alertmanager/config/alertmanager.yml"
            - "--storage.path=/alertmanager"
          ports:
            - containerPort: 9093
          volumeMounts:
            - name: config-volume
              mountPath: /etc/alertmanager/config
            - name: storage-volume
              mountPath: /alertmanager
      volumes:
        - name: config-volume
          configMap:
            name: alertmanager-config
        - name: storage-volume
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: alertmanager
  namespace: monitoring
spec:
  type: ClusterIP
  ports:
    - port: 9093
      targetPort: 9093
  selector:
    app: alertmanager

kubectl apply -f alertmanager-deployment.yaml
kubectl get pods -n monitoring -l app=alertmanager

(Optional) Ingress for UI:
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: alertmanager-ingress
  namespace: monitoring
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - alertmanager.svc.shrvnkummr.space
      secretName: alertmanager-tls
  rules:
    - host: alertmanager.svc.shrvnkummr.space
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: alertmanager
                port:
                  number: 9093


🔟 Alert Rules – Real Monitoring
We replaced the test alert with real rules.
prometheus-rules.yaml:
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-rules
  namespace: monitoring
data:
  alert.rules.yaml: |
    groups:

    # 1. Node health
    - name: node-alerts
      rules:
      - alert: NodeDown
        expr: up{job="kubernetes-nodes"} == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Node {{ $labels.instance }} is down"
          description: "Prometheus has not been able to scrape the node {{ $labels.instance }} for more than 2 minutes."

    # 2. Pod health
    - name: pod-alerts
      rules:
      - alert: PodRestartingTooMuch
        expr: increase(kube_pod_container_status_restarts_total[10m]) > 5
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Pod {{ $labels.pod }} in {{ $labels.namespace }} is restarting too often"
          description: "Pod {{ $labels.pod }} has restarted more than 5 times in the last 10 minutes."

      - alert: PodNotRunning
        expr: kube_pod_status_phase{phase=~"Failed|Unknown"} > 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Pod {{ $labels.pod }} in {{ $labels.namespace }} is in {{ $labels.phase }} state"
          description: "Pod {{ $labels.pod }} in {{ $labels.namespace }} is in an unexpected state ({{ $labels.phase }})."

    # 3. Resource usage
    - name: resource-usage
      rules:
      - alert: HighPodCPUUsage
        expr: |
          sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (pod, namespace)
          /
          sum(kube_pod_container_resource_limits_cpu_cores{container!=""}) by (pod, namespace)
          > 0.8
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High CPU usage on pod {{ $labels.pod }} in {{ $labels.namespace }}"
          description: "Pod {{ $labels.pod }} in namespace {{ $labels.namespace }} is using more than 80% of its CPU limit."

      - alert: HighPodMemoryUsage
        expr: |
          sum(container_memory_usage_bytes{container!=""}) by (pod, namespace)
          /
          sum(kube_pod_container_resource_limits_memory_bytes{container!=""}) by (pod, namespace)
          > 0.8
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High Memory usage on pod {{ $labels.pod }} in {{ $labels.namespace }}"
          description: "Pod {{ $labels.pod }} in namespace {{ $labels.namespace }} is using more than 80% of its memory limit."

      # Optional, needs node-exporter
      - alert: NodeDiskUsageHigh
        expr: |
          (node_filesystem_size_bytes{fstype!~"tmpfs|overlay"} - node_filesystem_free_bytes{fstype!~"tmpfs|overlay"})
          /
          node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}
          > 0.9
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Disk usage > 90% on {{ $labels.instance }}"
          description: "Node {{ $labels.instance }} has more than 90% disk space used for over 10 minutes."

Apply:
kubectl apply -f prometheus-rules.yaml
kubectl rollout restart deployment prometheus-deployment -n monitoring


1️⃣1️⃣ Verification Flow
Check rules loaded

 kubectl logs -n monitoring deploy/prometheus-deployment | grep "Loading rule file"


Check rules in UI


Open https://prometheus.svc.shrvnkummr.space


Go to Status → Rules → see node-alerts, pod-alerts, resource-usage.


Check alerts


Go to Alerts → see state changes (INACTIVE / PENDING / FIRING).


Check emails


When alert is FIRING → Alertmanager sends email to jinkateja2003@gmail.com.



1️⃣2️⃣ Optional: How to Test Quickly
Pod restart:

 kubectl delete pod <pod> -n <ns>


CPU spike:

 kubectl run cpu-burner -n default --image=busybox -- sh -c "while true; do :; done"


Node down (only in test env):


Drain / stop a node.


Each will eventually trigger its corresponding alert → email.

