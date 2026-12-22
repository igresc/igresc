# Sergi Castro

I make infrastructure easier to use and harder to break.

I'm a platform engineer in Barcelona. I work in observability and automate with Terraform and Flux. I built the rack that serves [my website](https://sergicastro.com).

In my current role as an observability engineer (2024 to now), I automated how teams join our monitoring platform, so it now takes one pull request. It's built on Grafana Mimir, Loki and Prometheus, and we manage it with Terraform and Flux on Google Cloud.

Before that, I spent two years helping Google Cloud customers fix their Kubernetes clusters. I passed the Certified Kubernetes Administrator exam in 2024.

At home I have six servers in a rack. My apps deploy from Git with Flux, but looking after the production cluster itself still takes too much work by hand. I'm moving it from k3s to Talos to make upgrades, backups and recovery easier. Staging has already moved. Terraform creates the virtual machines and Ansible sets up the hosts. My decision records and runbooks are in the [homelab docs](https://docs.igresc.com).

I wrote a [Kubernetes admission webhook in Go](https://github.com/igresc/validating-admission-webhook-go) that refuses any Pod without a memory limit. In [the article](https://sergicastro.com/writing/k8s-go-webhooks/), I follow a request from the API server to etcd.

- **Kubernetes:** GKE, k3s, Talos, Cilium
- **Cloud and infrastructure:** Google Cloud, Terraform, OpenTofu, Ansible
- **Delivery:** Flux, Kustomize, GitHub Actions
- **Observability:** Grafana Mimir, Loki, Prometheus, Alloy, OpenTelemetry
- **Code:** Go, Bash, Python

[Website](https://sergicastro.com) · [LinkedIn](https://www.linkedin.com/in/igresc/) · [Homelab docs](https://docs.igresc.com) · [Email](mailto:sergicastro2001@gmail.com)
