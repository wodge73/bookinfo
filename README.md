# bookinfo

Istio's Bookinfo sample application, kept as a test app for the lab's Kubernetes clusters.

## What is here

| File | What it holds |
|------|---------------|
| `deploy/bookinfo.yaml` | The four Bookinfo services (`details`, `ratings`, `reviews` and `productpage`), each with a Service on port 9080 and a ServiceAccount, and six Deployments (`reviews` in three versions), using the `docker.io/istio/examples-bookinfo-*` images at 1.20.2 |
| `deploy/bookinfo-gateway.yaml` | A Gateway API `Gateway` of class `istio` listening for HTTP on port 80, and an `HTTPRoute` that sends `/productpage`, `/static`, `/login`, `/logout` and `/api/v1/products` to `productpage` on port 9080 |

The manifests name no namespace, so they land in whichever namespace they are applied to. The Gateway needs Istio and the Gateway API on the cluster.

## How it was deployed

By Argo CD. The Application `bookinfo` in the GitOps repository `cd-wodgenet` pointed at this repository's `deploy` folder and deployed it to the namespace `dev`.

## State

Dormant, as checked on 4th December 2026. The only Application that points here is in the archived folder of the old c1 cluster (`clusters-k8s/archive/c1/argo/posture/full-booking/` in `cd-wodgenet`), and no current cluster deploys it.
