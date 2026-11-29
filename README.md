# AI-Powered CI/CD Failure Analysis

> A Kubernetes-based DevSecOps reference pipeline that builds, scans, deploys, and monitors a Node.js service—and uses a local language model to help explain pipeline failures.

![Architecture diagram](Architecture.png)

## At a glance

| Area | Technology |
| --- | --- |
| Source control and orchestration | GitHub, Jenkins |
| Build agents and deployment | Kubernetes, kops, kubectl |
| Container image build and registry | Kaniko, Docker Hub |
| Vulnerability gate | Trivy |
| Failure analysis and alerts | Python, Ollama, Slack |
| Metrics and dashboards | Prometheus, Grafana |
| Example application | Node.js, Express |

## How it works

### Successful build

1. A change is pushed to GitHub and starts a Jenkins pipeline.
2. Jenkins provisions a temporary multi-container Kubernetes agent.
3. The pipeline checks out the source, installs dependencies with `npm ci`, and runs the unit tests.
4. Kaniko builds and pushes a commit-tagged image without mounting the Docker socket.
5. Trivy scans the image for HIGH and CRITICAL vulnerabilities. The configured gate fails on findings.
6. If the scan passes, Jenkins applies the Kubernetes manifests and waits for the rollout.
7. Jenkins sends a success message to Slack. Prometheus and Grafana provide metrics visibility when configured.

### Failed build

Jenkins archives the stage logs and invokes the Python analyzer. The analyzer submits the available logs to the in-cluster Ollama API, writes an RCA report, and sends the report to Slack. If Ollama is unavailable, the analyzer produces a rule-based fallback analysis.

```text
GitHub → Jenkins → Tests → Kaniko build/push → Trivy gate → Kubernetes rollout
                         Failure → Python analyzer → Ollama RCA → Slack
```

## What this repository contains

- `Jenkinsfile` — declarative pipeline, dynamic Kubernetes agent definition, build/security/deploy stages, and notifications.
- `Dockerfile` — multi-stage Node.js runtime image definition.
- `ai-analyzer/analyze_failure.py` — log collection, Ollama request, fallback analysis, report output, and Slack notification.
- `Architecture.png` — high-level system diagram.
- `Jenkins-AI-Analyzer.txt` — detailed setup and operations guide.

### Before running the pipeline

The current checkout does **not** contain the application source or Kubernetes manifests, although the pipeline expects them. Add and commit these paths before creating a working build:

```text
app/
  package.json
  package-lock.json
  server.js
  server.test.js
k8s/
  deployment.yaml
  service.yaml
  hpa.yaml
```

The expected application exposes `/health`, `/api/products`, and `/metrics`. The manifests must use the `ai-cicd` namespace and the deployment image placeholder `REPLACE_IMAGE`, which Jenkins replaces with the image it built.

## Pipeline stages

| Stage | Responsibility |
| --- | --- |
| Checkout | Fetch source and record the commit identifier. |
| Install Dependencies | Run `npm ci` using the committed lockfile. |
| Run Unit Tests | Execute the application test suite. |
| Build and Push Docker Image | Build with Kaniko and push a commit-tagged image plus `latest`. |
| Trivy Security Scan | Fail the pipeline for configured HIGH/CRITICAL vulnerability findings. |
| Deploy to Kubernetes | Apply deployment, service, and HPA manifests; wait for rollout. |
| Post actions | Archive logs and send success or failure notifications. |

## Requirements

- An AWS account and a kops-managed Kubernetes cluster, or an equivalent Kubernetes cluster.
- A Jenkins controller with the Kubernetes plugin and permission to create agent pods.
- Helm, `kubectl`, and a configured Kubernetes context for cluster administration.
- A Docker Hub account or compatible registry.
- Ollama running in the cluster with the configured model available.
- A Slack incoming webhook, if Slack alerts are required.
- Prometheus and Grafana, if monitoring is required.

The detailed guide covers example cluster, Jenkins, Ollama, RBAC, and monitoring setup. Review all cloud sizing and networking choices before creating resources; they can incur charges.

## Jenkins configuration

Create these Jenkins credentials (the IDs are referenced by the pipeline):

| Credential ID | Jenkins type | Used for |
| --- | --- | --- |
| `dockerhub-creds` | Username with password | Registry push and Trivy registry authentication. Use a scoped access token where supported. |
| `slack-webhook` | Secret text | Slack success and failure messages. |

The pipeline currently sets `K8S_NAMESPACE=ai-cicd`, `OLLAMA_URL=http://ollama.ai-cicd.svc.cluster.local:11434`, and `OLLAMA_MODEL=tinyllama`. Ensure the service, model, and namespace match your deployment.

Create a Jenkins **Pipeline** job configured as **Pipeline script from SCM**, point it at this repository, and set the script path to `Jenkinsfile`.

## Local application checks

Once the expected `app/` directory is present:

```bash
cd app
npm ci
npm test
npm start
```

The service is expected to listen on port `3000`. Check `http://localhost:3000/health` and `http://localhost:3000/metrics`.

## Security and operational notes

- Kaniko avoids exposing the host Docker socket to build agents; it does not by itself make an entire pipeline secure.
- Keep registry credentials and webhook URLs in Jenkins Credentials. Never commit secrets, kubeconfig files, or live endpoints.
- The Trivy command in the pipeline focuses on vulnerability scanning and ignores unfixed issues. Review and tune this policy for your environment; a passing result is not proof that an image is secure.
- Treat AI-generated RCA as troubleshooting assistance, not a verified diagnosis. Review logs and recommendations before acting.
- Pipeline logs are sent to the configured Ollama service. Confirm log-retention and data-handling requirements before enabling analysis.
- Restrict Jenkins, Grafana, and application LoadBalancer access. Use TLS, least-privilege RBAC, secret management, and resource limits for real deployments.
- This repository is a reference/demo setup, not a claim of production readiness. Pin and regularly review images, plugins, and chart versions.

## Documentation

See [Jenkins-AI-Analyzer.txt](Jenkins-AI-Analyzer.txt) for the architecture notes, deployment walkthrough, credentials, monitoring configuration, troubleshooting, and demo scenarios.
