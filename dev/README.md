# OpenTelemetry Demo - MicroK8s Dev Loop

Development workflow for iterating on opentelemetry-demo services
deployed to a local MicroK8s Kubernetes cluster using Skaffold.

## Prerequisites

- **MicroK8s** with addons: `registry`, `dns`, `hostpath-storage`
- **Skaffold** v2.x+ (https://skaffold.dev/docs/install/)
- **Helm 3** (https://helm.sh/docs/intro/install/)
- **Docker** CLI (for building images)
- **16GB+ RAM** (8GB for minimal profile)

One-time setup:
    make k8s-setup
    make k8s-helm-deps

## Quick Start

    # Full stack with file watching (Ctrl+C to stop and clean up):
    make k8s-dev

    # Minimal (no Kafka, accounting, fraud-detection):
    make k8s-dev-minimal

## Access Points

| Service | URL |
|---------|-----|
| Webstore | http://localhost:8080/ |
| Jaeger UI | http://localhost:8080/jaeger/ui/ |
| Grafana | http://localhost:8080/grafana/ |
| Load Generator | http://localhost:8080/loadgen/ |
| Feature Flags | http://localhost:8080/feature/ |

Or via NodePort: http://<node-ip>:30080/

## Development Workflows

### Full stack dev loop (watch + auto-rebuild + auto-deploy)
    make k8s-dev

Edit any file under `src/<service>/`. Skaffold detects the change,
rebuilds only the affected service, pushes to the local registry,
and redeploys via Helm.

### Build and deploy once (no file watching)
    make k8s-run

### Build a single service image
    make k8s-build-one service=frontend

### View pod status
    make k8s-status

### Tail service logs
    make k8s-logs service=frontend

### Tear down
    make k8s-delete

## Architecture

Skaffold builds each service as a separate Docker image and pushes
to the MicroK8s built-in registry at `localhost:32000`. The Helm
chart is deployed with per-component `imageOverride` values injected
via Skaffold's `setValueTemplates`, mapping each artifact to its
Helm component.

The `flagd-ui` sidecar is a special case: it uses `default.image.*`
settings (set in `dev/microk8s-values.yaml`) rather than per-component
overrides, and is built via a pre-build hook.

Services not built from source (flagd, postgresql, valkey-cart) use
their upstream images as defined in the chart's default values.yaml.

## Troubleshooting

### Registry not accessible
    curl http://localhost:32000/v2/_catalog
    # Should return {"repositories":[...]}
    # If not: microk8s enable registry

### Pods stuck in ImagePullBackOff
    make k8s-status
    microk8s kubectl describe pod <pod-name> -n otel-demo
    # Check image name matches what was pushed to registry

### Insufficient resources
    microk8s kubectl top nodes
    # Use minimal profile: make k8s-dev-minimal

### Helm dependency errors
    make k8s-helm-deps
    # Re-downloads subchart dependencies (jaeger, prometheus, etc.)

### Clean up registry space
    make k8s-registry-clean
