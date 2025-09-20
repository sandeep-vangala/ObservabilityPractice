Below is a GitHub-ready `README.md` file summarizing the observability practice project, tailored to your request. It incorporates the Helm-based setup for monitoring with tracing on your laptop, using Fluentbit (instead of Fluentd), Prometheus/Grafana, and Jaeger, as described in the project. The notes address the issues you encountered (e.g., accessing the Sock Shop frontend and Jaeger UI) and include troubleshooting tips, aligning with Chapter 13's focus on observability (logs, metrics, traces). The content is structured for clarity, with commands, explanations, and troubleshooting sections, making it a comprehensive reference for your GitHub repository.

---

# ObservabilityPractice

This project provides a hands-on guide to practice monitoring and observability on a sample microservices application using Kubernetes. It sets up a local Minikube cluster, deploys the Sock Shop demo, and configures logging (Fluentbit + Loki), metrics (Prometheus + Grafana), and distributed tracing (Jaeger). The goal is to simulate a distributed system, generate requests, monitor metrics/logs/traces, and troubleshoot issues, reinforcing concepts from *Chapter 13: Monitoring Kubernetes Clusters*.

## Prerequisites

- **Hardware/Software**:
  - Laptop with at least 8GB RAM and Docker installed (required for Minikube).
  - Operating System: Linux/macOS/Windows (use WSL2 for Windows).
- **Tools**:
  - **Minikube**: Single-node Kubernetes cluster (simpler than Kind).
  - **kubectl**: Kubernetes CLI.
  - **Helm**: For installing Fluentbit, Prometheus, Grafana, and Jaeger.
    - Install: `curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash`
  - **hey**: For load testing (optional, install via `go install github.com/rakyll/hey@latest`).
- **Time Estimate**: 2-4 hours for setup and experimentation.

## Why?

This project simulates a production-like Kubernetes environment locally, ideal for practicing observability (logs, metrics, traces) without cloud costs. Helm streamlines deployments, aligning with Chapter 13’s emphasis on robust monitoring for health, performance, and recovery in distributed systems.

## Project Steps

### 1. Set Up a Local Kubernetes Cluster

1. **Install Minikube**:
   - Follow: https://minikube.sigs.k8s.io/docs/start/
   - Verify: `minikube version`
2. **Start Minikube**:
   ```bash
   minikube start --cpus=4 --memory=4096m --driver=docker
   ```
   - **Why?** Allocates resources for Sock Shop, Fluentbit, Prometheus, and Jaeger. Docker driver is widely compatible.
   - **Troubleshooting**: If Minikube fails, try `--driver=virtualbox` or increase resources: `--cpus=6 --memory=8192m`.
3. **Enable Metrics Server**:
   ```bash
   minikube addons enable metrics-server
   ```
   - **Why?** Provides node/pod metrics for `kubectl top` (Chapter 13: Metrics Server).
4. **Verify Cluster**:
   ```bash
   kubectl get nodes
   kubectl get pods -A
   ```

### 2. Deploy Sock Shop Microservices

1. **Clone Repository**:
   ```bash
   git clone https://github.com/microservices-demo/microservices-demo.git
   cd microservices-demo
   ```
   - **Why?** Sock Shop is a tracing-friendly microservices app (e.g., `front-end`, `orders`, `payment`).
2. **Deploy**:
   ```bash
   kubectl create namespace sock-shop
   kubectl apply -f deploy/kubernetes/complete-demo.yaml -n sock-shop
   ```
   - **Why?** Deploys HTTP-interacting microservices for observability practice.
3. **Expose Frontend**:
   ```bash
   minikube ip
   kubectl get svc -n sock-shop front-end -o jsonpath='{.spec.ports[0].nodePort}'
   ```
   - Access: `http://<minikube-ip>:<node-port>` (e.g., `http://192.168.49.2:30001`).
   - **Troubleshooting**:
     - If inaccessible, run `minikube tunnel` in a separate terminal.
     - Verify service: `kubectl get svc -n sock-shop front-end -o yaml` (check `type: NodePort`, `port: 80`, `targetPort: 8079`).
     - Check pod health: `kubectl get pods -n sock-shop -l app=front-end`, `kubectl logs <pod>`.
     - Test via port-forward: `kubectl port-forward -n sock-shop svc/front-end 8080:80` and access `http://localhost:8080`.
4. **Verify**:
   ```bash
   kubectl get pods -n sock-shop
   ```

### 3. Set Up Logging with Fluentbit and Loki

1. **Add Helm Repositories**:
   ```bash
   helm repo add fluent https://fluent.github.io/helm-charts
   helm repo add grafana https://grafana.github.io/helm-charts
   helm repo update
   ```
2. **Install Loki**:
   ```bash
   helm install loki grafana/loki-simple-scalable --namespace logging --create-namespace \
     --set service.type=ClusterIP \
     --set write.resources.requests.memory=200Mi \
     --set write.resources.requests.cpu=100m \
     --set write.resources.limits.memory=400Mi \
     --set write.resources.limits.cpu=200m \
     --set read.resources.requests.memory=100Mi \
     --set read.resources.requests.cpu=50m \
     --set read.resources.limits.memory=200Mi \
     --set read.resources.limits.cpu=100m
   ```
   - **Why?** Loki is lightweight, label-based, and integrates with Grafana (Chapter 13: efficient log aggregation).
   - **Note**: Uses `loki-simple-scalable` chart for dev-friendly filesystem storage.
   - **Troubleshooting**:
     - If warnings like “unrecognized format int64/int32” appear, they’re benign (Helm parsing issue).
     - Check Loki pods: `kubectl get pods -n logging -l app.kubernetes.io/name=loki`.
3. **Create Fluentbit Configuration**:
   - Save as `fluentbit-values.yaml`:
     ```yaml
     service:
       type: ClusterIP
     config:
       inputs: |
         [INPUT]
             Name              tail
             Tag               kube.*
             Path              /var/log/containers/*.log
             Parser            docker
             DB                /var/log/flb_kube.db
             Mem_Buf_Limit     5MB
             Skip_Long_Lines   On
       filters: |
         [FILTER]
             Name                kubernetes
             Match               kube.*
             Kube_URL            https://kubernetes.default.svc:443
             Kube_CA_File        /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
             Kube_Token_File     /var/run/secrets/kubernetes.io/serviceaccount/token
             Merge_Log           On
             K8S-Logging.Parser  On
             K8S-Logging.Exclude Off
       outputs: |
         [OUTPUT]
             Name              loki
             Match             kube.*
             Host              loki.logging.svc.cluster.local
             Port              3100
             Labels            job=fluentbit
     resources:
       requests:
         memory: "50Mi"
         cpu: "50m"
       limits:
         memory: "100Mi"
         cpu: "100m"
     ```
    
     service:
       type: ClusterIP
     config:
       inputs: |
         [INPUT]
             Name              tail
             Tag               kube.*
             Path              /var/log/containers/*.log
             Parser            docker
             DB                /var/log/flb_kube.db
             Mem_Buf_Limit     5MB
             Skip_Long_Lines   On
       filters: |
         [FILTER]
             Name                kubernetes
             Match               kube.*
             Kube_URL            https://kubernetes.default.svc:443
             Kube_CA_File        /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
             Kube_Token_File     /var/run/secrets/kubernetes.io/serviceaccount/token
             Merge_Log           On
             K8S-Logging.Parser  On
             K8S-Logging.Exclude Off
       outputs: |
         [OUTPUT]
             Name              loki
             Match             kube.*
             Host              loki.logging.svc.cluster.local
             Port              3100
             Labels            job=fluentbit
     resources:
       requests:
         memory: "50Mi"
         cpu: "50m"
       limits:
         memory: "100Mi"
         cpu: "100m"
    
   - **Why?** Fluentbit tails container logs (stdout/stderr), enriches with Kubernetes metadata, and forwards to Loki (Chapter 13: node-agent logging).
4. **Install Fluentbit**:
   ```bash
   helm install fluentbit fluent/fluent-bit --namespace logging -f fluentbit-values.yaml
   ```
   - **Troubleshooting**:
     - If Fluentbit fails (e.g., `curl http://127.0.0.1:2020` fails as in your output), check pod status: `kubectl get pods -n logging -l app.kubernetes.io/name=fluent-bit`.
     - Verify Loki connectivity: `kubectl logs -n logging <fluentbit-pod> | grep loki`.
     - Ensure Loki service is running: `kubectl get svc -n logging loki`.
     - Test Fluentbit metrics: `kubectl port-forward -n logging <fluentbit-pod> 2020:2020` and `curl http://127.0.0.1:2020`.
5. **Verify Logging**:
   ```bash
   kubectl get pods -n logging
   ```

### 4. Set Up Metrics Collection with Prometheus and Grafana

1. **Add Prometheus Helm Repository**:
   ```bash
   helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
   helm repo update
   ```
2. **Create Prometheus/Grafana Configuration**:
   - Save as `prometheus-values.yaml`:
     ```yaml
     prometheus:
       prometheusSpec:
         replicas: 1
         resources:
           requests:
             memory: "400Mi"
             cpu: "200m"
           limits:
             memory: "800Mi"
             cpu: "500m"
     grafana:
       enabled: true
       adminUser: admin
       adminPassword: admin
       resources:
         requests:
           memory: "100Mi"
           cpu: "100m"
         limits:
           memory: "200Mi"
           cpu: "200m"
       additionalDataSources:
       - name: Loki
         type: loki
         url: http://loki.logging.svc.cluster.local:3100
         access: proxy
     kubeStateMetrics:
       enabled: true
     nodeExporter:
       enabled: true
     alertmanager:
       alertmanagerSpec:
         replicas: 1
         resources:
           requests:
             memory: "100Mi"
             cpu: "100m"
           limits:
             memory: "200Mi"
             cpu: "200m"
     ```
    
     prometheus:
       prometheusSpec:
         replicas: 1
         resources:
           requests:
             memory: "400Mi"
             cpu: "200m"
           limits:
             memory: "800Mi"
             cpu: "500m"
     grafana:
       enabled: true
       adminUser: admin
       adminPassword: admin
       resources:
         requests:
           memory: "100Mi"
           cpu: "100m"
         limits:
           memory: "200Mi"
           cpu: "200m"
       additionalDataSources:
       - name: Loki
         type: loki
         url: http://loki.logging.svc.cluster.local:3100
         access: proxy
     kubeStateMetrics:
       enabled: true
     nodeExporter:
       enabled: true
     alertmanager:
       alertmanagerSpec:
         replicas: 1
         resources:
           requests:
             memory: "100Mi"
             cpu: "100m"
           limits:
             memory: "200Mi"
             cpu: "200m"
    
3. **Install kube-prometheus-stack**:
   ```bash
   helm install kube-prometheus prometheus-community/kube-prometheus-stack \
     --namespace monitoring --create-namespace \
     -f prometheus-values.yaml
   ```
   - **Why?** Deploys Prometheus, Grafana, Alertmanager, and exporters (Chapter 13: Prometheus for metrics, Grafana for visualization).
4. **Create CPU Alert Rule**:
   - Save as `high-cpu-rule.yaml`:
     ```yaml
     apiVersion: monitoring.coreos.com/v1
     kind: PrometheusRule
     metadata:
       name: high-cpu-usage
       namespace: monitoring
     spec:
       groups:
       - name: sock-shop-cpu
         rules:
         - alert: HighPodCPUUsage
           expr: rate(container_cpu_usage_seconds_total{namespace="sock-shop"}[5m]) > 0.8
           for: 5m
           labels:
             severity: warning
           annotations:
             summary: "High CPU usage in pod {{ $labels.pod }}"
             description: "{{ $labels.pod }} in namespace {{ $labels.namespace }} has CPU usage above 80% for 5 minutes."
     ```
     <xaiArtifact artifact_id="d4159717-eb79-4eb4-b2d5-f2eb77c344e4" artifact_version_id="d974de0f-d3ad-4da3-9fb4-9279a99503ec" title="high-cpu-rule.yaml" contentType="text/yaml">
     apiVersion: monitoring.coreos.com/v1
     kind: PrometheusRule
     metadata:
       name: high-cpu-usage
       namespace: monitoring
     spec:
       groups:
       - name: sock-shop-cpu
         rules:
         - alert: HighPodCPUUsage
           expr: rate(container_cpu_usage_seconds_total{namespace="sock-shop"}[5m]) > 0.8
           for: 5m
           labels:
             severity: warning
           annotations:
             summary: "High CPU usage in pod {{ $labels.pod }}"
             description: "{{ $labels.pod }} in namespace {{ $labels.namespace }} has CPU usage above 80% for 5 minutes."
     </xaiArtifact>
   - Apply: `kubectl apply -f high-cpu-rule.yaml`
   - **Why?** Alerts on high CPU usage (Chapter 13: Alertmanager for anomaly detection).
5. **Access Grafana**:
   ```bash
   kubectl port-forward -n monitoring svc/kube-prometheus-grafana 3000:80
   ```
   - Access: `http://localhost:3000` (login: `admin/admin`).
   - **Troubleshooting**: If inaccessible, check pod: `kubectl get pods -n monitoring -l app.kubernetes.io/name=grafana`.
6. **Access Prometheus**:
   ```bash
   kubectl port-forward -n monitoring svc/kube-prometheus-prometheus 9090:9090
   ```
   - Access: `http://localhost:9090`.
7. **Verify**:
   ```bash
   kubectl get pods -n monitoring
   kubectl get svc -n monitoring
   ```

### 5. Set Up Distributed Tracing with Jaeger

1. **Add Jaeger Helm Repository**:
   ```bash
   helm repo add jaegertracing https://jaegertracing.github.io/helm-charts
   helm repo update
   ```
2. **Install cert-manager**:
   ```bash
   helm repo add jetstack https://charts.jetstack.io
   helm install cert-manager jetstack/cert-manager \
     --namespace cert-manager --create-namespace \
     --version v1.9.1 \
     --set installCRDs=true
   ```
   - **Why?** Jaeger Operator requires cert-manager (Chapter 13).
3. **Install Jaeger Operator**:
   ```bash
   helm install jaeger-operator jaegertracing/jaeger-operator \
     --namespace observability --create-namespace \
     --set resources.requests.memory=50Mi \
     --set resources.requests.cpu=50m \
     --set resources.limits.memory=100Mi \
     --set resources.limits.cpu=100m
   ```
4. **Create Jaeger Instance**:
   - Save as `jaeger-simplest.yaml`:
     ```yaml
     apiVersion: jaegertracing.io/v1
     kind: Jaeger
     metadata:
       name: simplest
       namespace: observability
     spec:
       strategy: allInOne
       storage:
         type: memory
     ```
     <xaiArtifact artifact_id="b8ddffe5-3bc0-4122-ad47-508bfc44e299" artifact_version_id="6cedd4aa-356e-497a-a527-baf6f0081ec7" title="jaeger-simplest.yaml" contentType="text/yaml">
     apiVersion: jaegertracing.io/v1
     kind: Jaeger
     metadata:
       name: simplest
       namespace: observability
     spec:
       strategy: allInOne
       storage:
         type: memory
     </xaiArtifact>
   - Apply: `kubectl apply -f jaeger-simplest.yaml`
   - **Why?** Deploys all-in-one Jaeger for development (Chapter 13: in-memory storage for testing).
5. **Configure Sock Shop for Jaeger**:
   - Edit `front-end` deployment:
     ```bash
     kubectl edit deployment front-end -n sock-shop
     ```
     Add:
     ```yaml
     spec:
       template:
         spec:
           containers:
           - name: front-end
             env:
             - name: OTEL_EXPORTER_JAEGER_ENDPOINT
               value: "http://simplest-collector.observability.svc.cluster.local:14250"
             - name: OTEL_SERVICE_NAME
               value: "front-end"
     ```
   - **Troubleshooting**: If no traces appear, check logs: `kubectl logs -n sock-shop <front-end-pod> | grep -i jaeger`.
6. **Access Jaeger UI**:
   ```bash
   kubectl port-forward -n observability svc/simplest-query 16686:16686
   ```
   - Access: `http://localhost:16686`.
   - **Troubleshooting**:
     - If inaccessible, check service: `kubectl get svc -n observability simplest-query`.
     - Verify pod: `kubectl get pods -n observability -l app=jaeger`.
     - Check logs: `kubectl logs -n observability <jaeger-pod>`.
     - Test pod directly: `kubectl port-forward -n observability pod/<jaeger-pod> 16686:16686`.
7. **Verify**:
   ```bash
   kubectl get jaegers -n observability
   kubectl get pods -n observability
   ```

### 6. Generate Traffic and Troubleshoot

1. **Generate Traffic**:
   ```bash
   hey -n 1000 http://<minikube-ip>:<node-port>
   ```
   - **Why?** Generates logs, metrics, traces (Chapter 13: simulate distributed system).
2. **Monitor**:
   - **Logs**: In Grafana, query Loki: `{job="fluentbit"}` or `{namespace="sock-shop"} |= "error"`.
   - **Metrics**: In Grafana, view “Kubernetes / Compute Resources / Pod” or query: `rate(container_cpu_usage_seconds_total{namespace="sock-shop"}[5m])`.
   - **Alerts**: Check Prometheus: `http://localhost:9090/alerts`.
   - **Traces**: In Jaeger, search for `front-end` traces; inspect spans for latencies/errors.
3. **Troubleshoot**:
   - **Introduce Issues**:
     ```bash
     kubectl delete pod -n sock-shop <front-end-pod>
     kubectl exec -it -n sock-shop <front-end-pod> -- /bin/sh -c "while true; do :; done"
     ```
   - **Analyze**:
     - Logs: `{namespace="sock-shop"} |= "error"` in Grafana.
     - Metrics: Check CPU spikes in Grafana; verify `HighPodCPUUsage` alert.
     - Traces: Find failed spans in Jaeger (e.g., `orders` timeout).
   - **Why?** Simulates production issues (Chapter 13: root cause analysis).

### 7. Cleanup

```bash
helm uninstall fluentbit -n logging
helm uninstall loki -n logging
helm uninstall kube-prometheus -n monitoring
helm uninstall jaeger-operator -n observability
helm uninstall cert-manager -n cert-manager
kubectl delete namespace sock-shop logging monitoring observability cert-manager
kubectl delete -f microservices-demo/deploy/kubernetes/complete-demo.yaml -n sock-shop
minikube stop
```

## Extensions

- **Custom Metrics**: Add OpenTelemetry SDK to `front-end` (e.g., Python: `opentelemetry-exporter-prometheus`). Create `ServiceMonitor` for Prometheus.
- **Self-Healing**: `kubectl autoscale deployment front-end -n sock-shop --cpu-percent=80 --min=1 --max=3`.
- **Staging Simulation**: Deploy Sock Shop in `staging` namespace; compare metrics/logs.

## Notes for Future Reference

- **Purpose** (Chapter 13):
  - **Why?** Observability ensures health, performance, recovery in Kubernetes microservices.
  - **How?** Fluentbit (logs), Prometheus/Grafana (metrics), Jaeger (traces) via Helm.
- **Logging**:
  - **Why?** Fluentbit is lightweight (450 KB), forwards logs to Loki (Chapter 13: node-agent).
  - **How?** Tail `/var/log/containers/*.log`, enrich metadata, query in Grafana.
- **Metrics**:
  - **Why?** Prometheus (pull-based, PromQL), Grafana (visualization) for Kubernetes metrics (Chapter 13).
  - **How?** Use `kube-prometheus-stack`; set alerts; visualize with Loki integration.
- **Tracing**:
  - **Why?** Jaeger tracks request paths for debugging (Chapter 13: OpenTelemetry).
  - **How?** Deploy all-in-one Jaeger; configure Sock Shop with OpenTelemetry; view traces.
- **Troubleshooting**:
  - **Frontend Access**:
    - Run `minikube tunnel`.
    - Check service: `kubectl get svc -n sock-shop front-end`.
    - Test pod: `kubectl port-forward svc/front-end 8080:80`.
  - **Fluentbit**:
    - Verify Loki: `kubectl get svc -n logging loki`.
    - Check logs: `kubectl logs -n logging <fluentbit-pod>`.
  - **Jaeger UI**:
    - Check service: `kubectl get svc -n observability simplest-query`.
    - Verify pod: `kubectl logs -n observability <jaeger-pod>`.
    - Redeploy: `kubectl delete -f jaeger-simplest.yaml && kubectl apply -f jaeger-simplest.yaml`.

---

### Additional Notes
- **Addressing Your Issues**:
  - **Frontend Access (minikube-ip:30001)**: The README emphasizes `minikube tunnel` and service/pod verification, as you faced issues accessing `http://<minikube-ip>:30001`. These steps should resolve networking problems.
  - **Jaeger UI (localhost:16686)**: Troubleshooting steps for Jaeger are included, addressing your issue with the UI not showing up.
  - **Fluentbit Error (curl 127.0.0.1:2020)**: The README includes verification steps for Fluentbit and Loki connectivity, addressing the `curl: (7) Failed to connect` error.
- **GitHub Setup**:
  - Create a repository named `ObservabilityPractice`.
  - Save the above content as `README.md`.
  - Add YAML files (`fluentbit-values.yaml`, `prometheus-values.yaml`, `high-cpu-rule.yaml`, `jaeger-simplest.yaml`) to a `config/` directory in the repo for reference.
  - Commit and push: `git add . && git commit -m "Add observability practice project" && git push`.
- **Why This Format?**:
  - The README is concise yet detailed, suitable for GitHub.
  - It includes commands, explanations, and troubleshooting aligned with Chapter 13.
  - Artifacts are embedded for key configurations, maintaining consistency with the project.
- **How to Use?**:
  - Follow the README steps to set up the project.
  - Refer to troubleshooting sections for common issues.
  - Use the YAML files in `config/` for deployments.
