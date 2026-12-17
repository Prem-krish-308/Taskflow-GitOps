# TaskFlow GitOps — deployment source of truth

Argo CD tracks **main**. There are no separate environment branches. The
application source, Jenkins files, and Terraform are in
[Taskflow-CICD](https://github.com/Prem-krish-308/Taskflow-CICD).

- `argocd/projects/`: nonprod and prod project policies, applied to their respective clusters.
- `argocd/{dev,qa,preprod,prod}/`: four Applications per environment (common plus three services).
- `helm/charts/`: shared service deployment, service, optional ingress and ServiceMonitor templates.
- `helm/environments/<env>/`: image repository, full SHA tag, digest and environment overrides.
- `releases/`: frozen release snapshots, never delete while supported for promotion/rollback.
- `monitoring/`: kube-prometheus-stack values, PrometheusRule, dashboard ConfigMap and original dashboard JSON.

Jenkins writes Dev image values on develop builds. Release preparation freezes
a validated GitOps commit. Promotion and rollback change environment image
references and release records; Argo CD reconciles desired state automatically.
No manual Kubernetes tag edits or image rebuilds are needed for promotions.

Current release: 1.2.0. The existing image digests, source SHA, GitOps revision
and release records are retained. Install Prometheus Operator CRDs before syncing
the ServiceMonitor-enabled apps on a fresh cluster. Grafana session cookies
are distinct for nonprod and prod.

Only frontend is externally routed. Dev, QA and Preprod share the nonprod ALB;
Prod has its own cluster and ALB. The current live lab ingress CIDRs are open
and HTTP is enabled. Before serving real users, configure your approved CIDRs
and owned DNS/ACM TLS certificates; do not publish this unauthenticated learning
app on the public Internet. Never map static ALB IPs for durable DNS.
