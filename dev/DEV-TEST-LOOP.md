# Dev/Test Loop: OpenTelemetry Demo on MicroK8s with Skaffold

## Overview

This document provides a complete implementation plan for a Skaffold-based development loop that builds all opentelemetry-demo services locally and deploys them to a MicroK8s cluster via the Helm chart.

**Architecture:**
```
Source code (src/**)
    │
    ▼
Skaffold (file watch + build + deploy)
    │
    ├─ Build: docker build per service
    │     └─ Push to localhost:32000 (MicroK8s registry)
    │
    └─ Deploy: helm upgrade using local chart
          └─ setValueTemplates maps each artifact
               to components.{service}.imageOverride
```

**Key design decision:** The Helm chart constructs images as `{repository}:{tag}-{component}` (shared repo, tag-suffixed per component). Skaffold requires unique image names per artifact. Solution: each service gets its own image name (e.g., `localhost:32000/otel-demo/frontend`) and Skaffold's `setValueTemplates` maps each to its component's `imageOverride.repository` and `imageOverride.tag` in the Helm values.

---

## Prerequisites

```bash
# MicroK8s (already installed)
microk8s enable registry dns hostpath-storage
microk8s status --wait-ready

# Skaffold
curl -Lo skaffold https://storage.googleapis.com/skaffold/releases/latest/skaffold-linux-amd64
chmod +x skaffold && sudo mv skaffold /usr/local/bin/

# Helm 3
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Configure kubectl alias (optional)
alias kubectl='microk8s kubectl'

# Verify registry is accessible
curl -s http://localhost:32000/v2/_catalog
```

**System requirements:** Minimum 16GB RAM for full stack, 8GB for minimal profile.

---

## Files to Create

### 1. `skaffold.yaml` (project root)

```yaml
apiVersion: skaffold/v4beta11
kind: Config
metadata:
  name: opentelemetry-demo

build:
  tagPolicy:
    sha256: {}
  local:
    push: true
    useBuildkit: true
    concurrency: 4

  hooks:
    before:
      # flagd-ui is a sidecar in the flagd pod. It uses default.image.* (not imageOverride),
      # so we build it separately with a static tag matching dev/microk8s-values.yaml defaults.
      - command: ["sh", "-c", "docker build -t localhost:32000/otel-demo:dev-flagd-ui -f src/flagd-ui/Dockerfile . && docker push localhost:32000/otel-demo:dev-flagd-ui"]
        os: [linux, darwin]

  artifacts:
    # ── .NET services ──
    - image: localhost:32000/otel-demo/accounting
      context: .
      docker:
        dockerfile: src/accounting/Dockerfile
      dependencies:
        paths: ["src/accounting/**"]
        ignore: ["**/*.md"]

    - image: localhost:32000/otel-demo/cart
      context: .
      docker:
        dockerfile: src/cart/src/Dockerfile
      dependencies:
        paths: ["src/cart/**"]
        ignore: ["**/*.md"]

    # ── Go services ──
    - image: localhost:32000/otel-demo/checkout
      context: .
      docker:
        dockerfile: src/checkout/Dockerfile
      dependencies:
        paths: ["src/checkout/**"]
        ignore: ["**/*.md"]

    - image: localhost:32000/otel-demo/product-catalog
      context: .
      docker:
        dockerfile: src/product-catalog/Dockerfile
      dependencies:
        paths: ["src/product-catalog/**"]
        ignore: ["**/*.md"]

    # ── Rust service ──
    - image: localhost:32000/otel-demo/shipping
      context: .
      docker:
        dockerfile: src/shipping/Dockerfile
      dependencies:
        paths: ["src/shipping/**"]
        ignore: ["**/*.md"]

    # ── Java services (with build arg) ──
    - image: localhost:32000/otel-demo/ad
      context: .
      docker:
        dockerfile: src/ad/Dockerfile
        buildArgs:
          OTEL_JAVA_AGENT_VERSION: "2.23.0"
      dependencies:
        paths: ["src/ad/**"]
        ignore: ["**/*.md"]

    - image: localhost:32000/otel-demo/fraud-detection
      context: .
      docker:
        dockerfile: src/fraud-detection/Dockerfile
        buildArgs:
          OTEL_JAVA_AGENT_VERSION: "2.23.0"
      dependencies:
        paths: ["src/fraud-detection/**"]
        ignore: ["**/*.md"]

    - image: localhost:32000/otel-demo/kafka
      context: .
      docker:
        dockerfile: src/kafka/Dockerfile
        buildArgs:
          OTEL_JAVA_AGENT_VERSION: "2.23.0"
      dependencies:
        paths: ["src/kafka/**"]
        ignore: ["**/*.md"]

    # ── C++ service ──
    - image: localhost:32000/otel-demo/currency
      context: .
      docker:
        dockerfile: src/currency/Dockerfile
        buildArgs:
          OPENTELEMETRY_CPP_VERSION: "1.24.0"
      dependencies:
        paths: ["src/currency/**"]
        ignore: ["**/*.md"]

    # ── Ruby service ──
    - image: localhost:32000/otel-demo/email
      context: .
      docker:
        dockerfile: src/email/Dockerfile
      dependencies:
        paths: ["src/email/**"]
        ignore: ["**/*.md"]

    # ── Node.js services ──
    - image: localhost:32000/otel-demo/frontend
      context: .
      docker:
        dockerfile: src/frontend/Dockerfile
      dependencies:
        paths: ["src/frontend/**", "pb/**"]
        ignore: ["**/*.md", "src/frontend/node_modules/**"]

    - image: localhost:32000/otel-demo/payment
      context: .
      docker:
        dockerfile: src/payment/Dockerfile
      dependencies:
        paths: ["src/payment/**", "pb/**"]
        ignore: ["**/*.md"]

    # ── Python services ──
    - image: localhost:32000/otel-demo/recommendation
      context: .
      docker:
        dockerfile: src/recommendation/Dockerfile
      dependencies:
        paths: ["src/recommendation/**"]
        ignore: ["**/*.md"]

    - image: localhost:32000/otel-demo/product-reviews
      context: .
      docker:
        dockerfile: src/product-reviews/Dockerfile
      dependencies:
        paths: ["src/product-reviews/**"]
        ignore: ["**/*.md"]

    - image: localhost:32000/otel-demo/load-generator
      context: .
      docker:
        dockerfile: src/load-generator/Dockerfile
      dependencies:
        paths: ["src/load-generator/**"]
        ignore: ["**/*.md"]

    - image: localhost:32000/otel-demo/llm
      context: .
      docker:
        dockerfile: src/llm/Dockerfile
      dependencies:
        paths: ["src/llm/**"]
        ignore: ["**/*.md"]

    # ── PHP service ──
    - image: localhost:32000/otel-demo/quote
      context: .
      docker:
        dockerfile: src/quote/Dockerfile
      dependencies:
        paths: ["src/quote/**"]
        ignore: ["**/*.md"]

    # ── Envoy proxy ──
    - image: localhost:32000/otel-demo/frontend-proxy
      context: .
      docker:
        dockerfile: src/frontend-proxy/Dockerfile
      dependencies:
        paths: ["src/frontend-proxy/**"]
        ignore: ["**/*.md"]

    # ── Nginx ──
    - image: localhost:32000/otel-demo/image-provider
      context: .
      docker:
        dockerfile: src/image-provider/Dockerfile
      dependencies:
        paths: ["src/image-provider/**"]
        ignore: ["**/*.md"]

deploy:
  helm:
    releases:
      - name: otel-demo
        chartPath: ../opentelemetry-helm-charts/charts/opentelemetry-demo
        namespace: otel-demo
        createNamespace: true
        valuesFiles:
          - dev/microk8s-values.yaml
        setValueTemplates:
          # ── Image overrides: map each Skaffold artifact to its Helm component ──
          # Skaffold sanitizes image names: all non-alphanumeric chars become _
          # localhost:32000/otel-demo/accounting -> localhost_32000_otel_demo_accounting

          # accounting
          components.accounting.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_accounting}}"
          components.accounting.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_accounting}}"

          # ad
          components.ad.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_ad}}"
          components.ad.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_ad}}"

          # cart
          components.cart.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_cart}}"
          components.cart.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_cart}}"

          # checkout
          components.checkout.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_checkout}}"
          components.checkout.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_checkout}}"

          # currency
          components.currency.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_currency}}"
          components.currency.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_currency}}"

          # email
          components.email.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_email}}"
          components.email.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_email}}"

          # fraud-detection
          components.fraud-detection.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_fraud_detection}}"
          components.fraud-detection.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_fraud_detection}}"

          # frontend
          components.frontend.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_frontend}}"
          components.frontend.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_frontend}}"

          # frontend-proxy
          components.frontend-proxy.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_frontend_proxy}}"
          components.frontend-proxy.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_frontend_proxy}}"

          # image-provider
          components.image-provider.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_image_provider}}"
          components.image-provider.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_image_provider}}"

          # kafka
          components.kafka.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_kafka}}"
          components.kafka.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_kafka}}"

          # llm
          components.llm.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_llm}}"
          components.llm.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_llm}}"

          # load-generator
          components.load-generator.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_load_generator}}"
          components.load-generator.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_load_generator}}"

          # payment
          components.payment.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_payment}}"
          components.payment.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_payment}}"

          # product-catalog
          components.product-catalog.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_product_catalog}}"
          components.product-catalog.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_product_catalog}}"

          # product-reviews
          components.product-reviews.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_product_reviews}}"
          components.product-reviews.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_product_reviews}}"

          # quote
          components.quote.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_quote}}"
          components.quote.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_quote}}"

          # recommendation
          components.recommendation.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_recommendation}}"
          components.recommendation.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_recommendation}}"

          # shipping
          components.shipping.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_shipping}}"
          components.shipping.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_shipping}}"

portForward:
  - resourceType: service
    resourceName: frontend-proxy
    namespace: otel-demo
    port: 8080
    localPort: 8080

profiles:
  # Minimal profile: excludes Kafka-dependent services for lighter footprint
  - name: minimal
    build:
      artifacts:
        # Same as main but WITHOUT: accounting, fraud-detection, kafka
        # (Copy all artifacts from above except those three)
        - image: localhost:32000/otel-demo/cart
          context: .
          docker:
            dockerfile: src/cart/src/Dockerfile
          dependencies:
            paths: ["src/cart/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/checkout
          context: .
          docker:
            dockerfile: src/checkout/Dockerfile
          dependencies:
            paths: ["src/checkout/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/product-catalog
          context: .
          docker:
            dockerfile: src/product-catalog/Dockerfile
          dependencies:
            paths: ["src/product-catalog/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/shipping
          context: .
          docker:
            dockerfile: src/shipping/Dockerfile
          dependencies:
            paths: ["src/shipping/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/ad
          context: .
          docker:
            dockerfile: src/ad/Dockerfile
            buildArgs:
              OTEL_JAVA_AGENT_VERSION: "2.23.0"
          dependencies:
            paths: ["src/ad/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/currency
          context: .
          docker:
            dockerfile: src/currency/Dockerfile
            buildArgs:
              OPENTELEMETRY_CPP_VERSION: "1.24.0"
          dependencies:
            paths: ["src/currency/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/email
          context: .
          docker:
            dockerfile: src/email/Dockerfile
          dependencies:
            paths: ["src/email/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/frontend
          context: .
          docker:
            dockerfile: src/frontend/Dockerfile
          dependencies:
            paths: ["src/frontend/**", "pb/**"]
            ignore: ["**/*.md", "src/frontend/node_modules/**"]
        - image: localhost:32000/otel-demo/payment
          context: .
          docker:
            dockerfile: src/payment/Dockerfile
          dependencies:
            paths: ["src/payment/**", "pb/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/recommendation
          context: .
          docker:
            dockerfile: src/recommendation/Dockerfile
          dependencies:
            paths: ["src/recommendation/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/product-reviews
          context: .
          docker:
            dockerfile: src/product-reviews/Dockerfile
          dependencies:
            paths: ["src/product-reviews/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/load-generator
          context: .
          docker:
            dockerfile: src/load-generator/Dockerfile
          dependencies:
            paths: ["src/load-generator/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/llm
          context: .
          docker:
            dockerfile: src/llm/Dockerfile
          dependencies:
            paths: ["src/llm/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/quote
          context: .
          docker:
            dockerfile: src/quote/Dockerfile
          dependencies:
            paths: ["src/quote/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/frontend-proxy
          context: .
          docker:
            dockerfile: src/frontend-proxy/Dockerfile
          dependencies:
            paths: ["src/frontend-proxy/**"]
            ignore: ["**/*.md"]
        - image: localhost:32000/otel-demo/image-provider
          context: .
          docker:
            dockerfile: src/image-provider/Dockerfile
          dependencies:
            paths: ["src/image-provider/**"]
            ignore: ["**/*.md"]
      hooks:
        before:
          - command: ["sh", "-c", "docker build -t localhost:32000/otel-demo:dev-flagd-ui -f src/flagd-ui/Dockerfile . && docker push localhost:32000/otel-demo:dev-flagd-ui"]
            os: [linux, darwin]
    deploy:
      helm:
        releases:
          - name: otel-demo
            chartPath: ../opentelemetry-helm-charts/charts/opentelemetry-demo
            namespace: otel-demo
            createNamespace: true
            valuesFiles:
              - dev/microk8s-values.yaml
            setValues:
              components.accounting.enabled: "false"
              components.fraud-detection.enabled: "false"
              components.kafka.enabled: "false"
            setValueTemplates:
              components.ad.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_ad}}"
              components.ad.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_ad}}"
              components.cart.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_cart}}"
              components.cart.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_cart}}"
              components.checkout.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_checkout}}"
              components.checkout.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_checkout}}"
              components.currency.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_currency}}"
              components.currency.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_currency}}"
              components.email.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_email}}"
              components.email.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_email}}"
              components.frontend.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_frontend}}"
              components.frontend.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_frontend}}"
              components.frontend-proxy.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_frontend_proxy}}"
              components.frontend-proxy.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_frontend_proxy}}"
              components.image-provider.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_image_provider}}"
              components.image-provider.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_image_provider}}"
              components.llm.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_llm}}"
              components.llm.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_llm}}"
              components.load-generator.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_load_generator}}"
              components.load-generator.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_load_generator}}"
              components.payment.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_payment}}"
              components.payment.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_payment}}"
              components.product-catalog.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_product_catalog}}"
              components.product-catalog.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_product_catalog}}"
              components.product-reviews.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_product_reviews}}"
              components.product-reviews.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_product_reviews}}"
              components.quote.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_quote}}"
              components.quote.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_quote}}"
              components.recommendation.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_recommendation}}"
              components.recommendation.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_recommendation}}"
              components.shipping.imageOverride.repository: "{{.IMAGE_REPO_localhost_32000_otel_demo_shipping}}"
              components.shipping.imageOverride.tag: "{{.IMAGE_TAG_localhost_32000_otel_demo_shipping}}"
```

### 2. `dev/microk8s-values.yaml`

```yaml
# Helm values for local MicroK8s development with Skaffold
#
# These are layered on top of the chart's default values.yaml.
# Most component images are overridden by Skaffold's setValueTemplates.
# The default.image.* settings below are used by the flagd-ui sidecar
# (which inherits from defaults, not per-component imageOverride).

default:
  image:
    repository: localhost:32000/otel-demo
    tag: "dev"
    pullPolicy: Always
  replicas: 1

components:
  # Reduce load generator intensity for local dev
  load-generator:
    enabled: true
    env:
      - name: LOCUST_WEB_HOST
        value: "0.0.0.0"
      - name: LOCUST_WEB_PORT
        value: "8089"
      - name: LOCUST_USERS
        value: "3"
      - name: LOCUST_SPAWN_RATE
        value: "1"
      - name: LOCUST_HOST
        value: http://frontend-proxy:8080
      - name: LOCUST_HEADLESS
        value: "false"
      - name: LOCUST_AUTOSTART
        value: "true"
      - name: LOCUST_BROWSER_TRAFFIC_ENABLED
        value: "false"
      - name: PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION
        value: python
      - name: FLAGD_HOST
        value: flagd
      - name: FLAGD_PORT
        value: "8013"
      - name: FLAGD_OFREP_PORT
        value: "8016"
      - name: OTEL_EXPORTER_OTLP_ENDPOINT
        value: http://$(OTEL_COLLECTOR_NAME):4317
    resources:
      limits:
        memory: 500Mi

  recommendation:
    resources:
      limits:
        memory: 200Mi

  # Expose frontend-proxy via NodePort for direct browser access
  frontend-proxy:
    service:
      type: NodePort
      port: 8080
      nodePort: 30080

# Reduce telemetry backend resources for local dev
opensearch:
  resources:
    requests:
      memory: 256Mi
    limits:
      memory: 800Mi

prometheus:
  server:
    resources:
      limits:
        memory: 300Mi
```

### 3. Makefile additions (append to existing Makefile)

```makefile
# ============================
# MicroK8s / Skaffold Targets
# ============================

SKAFFOLD_NAMESPACE ?= otel-demo
HELM_CHART_PATH ?= ../opentelemetry-helm-charts/charts/opentelemetry-demo

.PHONY: k8s-setup
k8s-setup: ## One-time MicroK8s setup: enable registry, dns, storage
	microk8s enable registry dns hostpath-storage
	microk8s status --wait-ready
	@echo "MicroK8s is ready. Registry at localhost:32000"

.PHONY: k8s-helm-deps
k8s-helm-deps: ## Download Helm chart dependencies (run once)
	helm dependency update $(HELM_CHART_PATH)

.PHONY: k8s-dev
k8s-dev: ## Start Skaffold dev loop (full stack, file watching, port-forward)
	skaffold dev --port-forward --namespace=$(SKAFFOLD_NAMESPACE)

.PHONY: k8s-dev-minimal
k8s-dev-minimal: ## Start Skaffold dev loop (minimal set, no Kafka/accounting/fraud)
	skaffold dev --port-forward --namespace=$(SKAFFOLD_NAMESPACE) -p minimal

.PHONY: k8s-run
k8s-run: ## Build and deploy once (no file watching)
	skaffold run --namespace=$(SKAFFOLD_NAMESPACE)

.PHONY: k8s-build
k8s-build: ## Build all images and push to local registry (no deploy)
	skaffold build

.PHONY: k8s-build-one
k8s-build-one: ## Build a single service: make k8s-build-one service=frontend
ifdef service
	skaffold build -b localhost:32000/otel-demo/$(service)
else
	@echo "Usage: make k8s-build-one service=<service-name>"
endif

.PHONY: k8s-delete
k8s-delete: ## Tear down the Skaffold deployment
	skaffold delete --namespace=$(SKAFFOLD_NAMESPACE)

.PHONY: k8s-status
k8s-status: ## Show pod status in the otel-demo namespace
	microk8s kubectl get pods -n $(SKAFFOLD_NAMESPACE) -o wide

.PHONY: k8s-logs
k8s-logs: ## Tail logs for a service: make k8s-logs service=frontend
ifdef service
	microk8s kubectl logs -n $(SKAFFOLD_NAMESPACE) -l app.kubernetes.io/component=$(service) -f --tail=100
else
	@echo "Usage: make k8s-logs service=<service-name>"
endif

.PHONY: k8s-port-forward
k8s-port-forward: ## Port-forward frontend-proxy to localhost:8080
	microk8s kubectl port-forward -n $(SKAFFOLD_NAMESPACE) svc/otel-demo-frontend-proxy 8080:8080

.PHONY: k8s-render
k8s-render: ## Dry-run: render Helm templates with Skaffold image substitution
	skaffold render --namespace=$(SKAFFOLD_NAMESPACE)

.PHONY: k8s-registry-clean
k8s-registry-clean: ## Remove all dev images from local registry
	@echo "Cleaning localhost:32000/otel-demo images..."
	@for repo in $$(curl -s http://localhost:32000/v2/_catalog | python3 -c "import sys,json; [print(r) for r in json.load(sys.stdin).get('repositories',[]) if r.startswith('otel-demo')]"); do \
		for tag in $$(curl -s "http://localhost:32000/v2/$$repo/tags/list" | python3 -c "import sys,json; [print(t) for t in json.load(sys.stdin).get('tags',[]) or []]"); do \
			echo "  Deleting $$repo:$$tag"; \
			digest=$$(curl -sI -H "Accept: application/vnd.docker.distribution.manifest.v2+json" "http://localhost:32000/v2/$$repo/manifests/$$tag" | grep -i Docker-Content-Digest | awk '{print $$2}' | tr -d '\r'); \
			curl -s -X DELETE "http://localhost:32000/v2/$$repo/manifests/$$digest" > /dev/null; \
		done; \
	done
	@echo "Done. Run registry garbage collection to reclaim space: microk8s kubectl exec -n container-registry deploy/registry -- /bin/registry garbage-collect /etc/docker/registry/config.yml"
```

### 4. `dev/README.md`

```markdown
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
```

---

## Implementation Sequence

1. Create `dev/` directory (if not exists)
2. Create `dev/microk8s-values.yaml`
3. Create `skaffold.yaml` at project root
4. Append k8s targets to `Makefile`
5. Create `dev/README.md`
6. Run `make k8s-helm-deps` (download Helm subchart dependencies)

## Verification Steps

1. **Dry-run render**: `make k8s-render` - verify Helm output has correct image refs
2. **Build all**: `make k8s-build` - verify all 19 images build and push
3. **Full deploy**: `make k8s-run` - verify all pods start
4. **Dev loop test**: `make k8s-dev` → edit `src/frontend/` → verify only frontend rebuilds
5. **Access**: `curl http://localhost:8080` - verify frontend responds
6. **Minimal**: `make k8s-dev-minimal` - verify reduced footprint

## Key Reference Files

| File | Purpose |
|------|---------|
| `.env` | Build arg versions (OTEL_JAVA_AGENT_VERSION, etc.) |
| `docker-compose.yml` | Canonical service definitions and Dockerfiles |
| `../opentelemetry-helm-charts/charts/opentelemetry-demo/values.yaml` | Helm chart component definitions |
| `../opentelemetry-helm-charts/charts/opentelemetry-demo/templates/_objects.tpl` | Image construction logic (line 55) |

## Notes

- **Build arg versions**: The `OTEL_JAVA_AGENT_VERSION` and `OPENTELEMETRY_CPP_VERSION`
  values in `skaffold.yaml` are pinned. When `.env` updates these, also update `skaffold.yaml`.
- **Tag policy**: Uses `sha256` (content-hash). Images only rebuild when source changes.
  Unchanged services are skipped entirely.
- **flagd-ui sidecar**: Changes to `src/flagd-ui/` require restarting `skaffold dev`
  (the pre-build hook doesn't participate in file watching).
- **Context: `.`**: All Dockerfiles use the project root as build context. The
  `dependencies.paths` per artifact restrict file-watching to relevant directories.
