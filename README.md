# AI-Powered CI/CD Failure Analyzer

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Jenkins](https://img.shields.io/badge/Jenkins-Kubernetes-D24939?logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.31-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Docker](https://img.shields.io/badge/Docker-Hub-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

An end-to-end DevSecOps CI/CD project that builds, tests, scans, deploys, monitors, and troubleshoots a Node.js application on Kubernetes. When a Jenkins stage fails, collected logs are analyzed by a local Ollama model and a structured root-cause report is sent to Slack.

<p align="center">
  <img src="Architecture.png" alt="AI-powered CI/CD pipeline architecture" width="900">
</p>

---

## Highlights

- Dynamic Jenkins agent pods running inside Kubernetes
- Dockerfile builds with Kaniko, without mounting the Docker socket
- Automated dependency installation and Jest unit tests
- Trivy vulnerability gates for HIGH and CRITICAL findings
- Rolling Kubernetes deployments with readiness and liveness probes
- Horizontal Pod Autoscaling based on CPU utilization
- Ollama-powered root-cause analysis and fallback analysis
- Slack notifications for success and failure events
- Prometheus-compatible application metrics
- Jenkins build logs and AI reports archived as artifacts

## Architecture

```text
GitHub
  │
  ▼
Jenkins Controller
  │ creates an ephemeral Kubernetes agent pod
  ▼
Node.js ──> Jest Tests ──> Kaniko ──> Docker Hub
                                      │
                                      ▼
                                   Trivy Scan
                                      │
                                      ▼
                               Kubernetes Deployment
                                      │
                       ┌──────────────┴──────────────┐
                       ▼                             ▼
                 Prometheus                     Grafana
                                                       │
                                      Failure logs ──► Ollama ──► Slack
```

## Pipeline Flow

| Stage | Purpose |
|---|---|
| Checkout | Checks out source code and records the short Git commit SHA |
| Install Dependencies | Runs `npm ci` inside the Node.js container |
| Run Unit Tests | Executes Jest tests |
| Build and Push Docker Image | Builds and pushes commit-tagged and `latest` images with Kaniko |
| Trivy Security Scan | Blocks HIGH or CRITICAL unfixed vulnerabilities |
| Deploy to Kubernetes | Applies deployment, Service, and HPA manifests |

When a stage fails, the pipeline:

1. Archives collected logs.
2. Sends the failed-stage context and log output to Ollama.
3. Requests a structured RCA containing evidence, root cause, fix, and prevention.
4. Generates `ai-report/failure-analysis.txt`.
5. Posts the report to Slack.

If Ollama is unavailable, the Python analyzer uses keyword-based fallback guidance.

## Technology Stack

| Area | Technology |
|---|---|
| Application | Node.js 22, Express 5 |
| Testing | Jest, Supertest |
| CI | Jenkins Pipeline, Kubernetes agent pods |
| Container Build | Docker, Kaniko |
| Security | Trivy |
| Registry | Docker Hub |
| Orchestration | Kubernetes |
| AI Analysis | Ollama, TinyLlama |
| Notifications | Slack Incoming Webhooks |
| Observability | Prometheus, Grafana |

## Application Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Application status and version |
| `GET` | `/health` | Kubernetes health endpoint |
| `GET` | `/api/products` | Sample product data |
| `GET` | `/metrics` | Prometheus metrics |

## Repository Structure

```text
.
├── ai-analyzer/
│   └── analyze_failure.py       # Ollama RCA and Slack reporting
├── app/
│   ├── server.js                # Express application
│   ├── server.test.js           # Jest/Supertest tests
│   ├── package.json
│   └── package-lock.json
├── k8s/
│   ├── deployment.yaml          # 2-replica deployment and probes
│   ├── hpa.yaml                 # CPU-based horizontal autoscaling
│   └── service.yaml             # LoadBalancer Service
├── Architecture.png             # Project architecture diagram
├── Dockerfile                   # Secure multi-stage Node.js image
├── Jenkins-AI-Analyzer.txt      # Project and implementation notes
├── Jenkinsfile                  # Jenkins CI/CD pipeline
└── LICENSE
```

## Prerequisites

- Kubernetes cluster with dynamic Jenkins agents
- Jenkins controller installed in the cluster
- Jenkins Kubernetes plugin
- Jenkins service account named `jenkins`
- Docker Hub account
- Slack incoming webhook
- Ollama running inside the cluster
- `metrics-server` for HPA CPU metrics
- Cluster access for the Jenkins kubectl container

## Jenkins Setup

### 1. Create Jenkins credentials

Create the following Jenkins credentials:

| Credential ID | Type | Value |
|---|---|---|
| `dockerhub-creds` | Username with password | Docker Hub username and access token |
| `slack-webhook` | Secret text | Slack incoming webhook URL |

The pipeline uses Docker Hub images with the Docker Hub username as the namespace.

### 2. Deploy Ollama

The pipeline calls:

```text
http://ollama.ai-cicd.svc.cluster.local:11434
```

Deploy Ollama and the `tinyllama` model in the `ai-cicd` namespace, or update `OLLAMA_URL` and `OLLAMA_MODEL` in `Jenkinsfile`.

### 3. Prepare Kubernetes namespaces and permissions

```bash
kubectl create namespace ai-cicd
kubectl create namespace jenkins
```

Ensure the Jenkins service account can:

- Create temporary agent pods
- Create, update, and roll out resources in `ai-cicd`
- Read pod and deployment status

The pipeline applies `k8s/deployment.yaml`, `k8s/service.yaml`, and `k8s/hpa.yaml` in that namespace.

### 4. Create and run the Jenkins job

1. Add the repository as a Pipeline job.
2. Set the pipeline definition to **Pipeline script from SCM**.
3. Select GitHub and enter this repository URL.
4. Set the script path to `Jenkinsfile`.
5. Run the pipeline.

## Local Development

Run the application locally:

```bash
cd app
npm ci
npm test
npm start
```

The application will start on `http://localhost:3000`.

Test the available endpoints:

```bash
curl http://localhost:3000/
curl http://localhost:3000/health
curl http://localhost:3000/api/products
curl http://localhost:3000/metrics
```

## Build the Container Image

```bash
docker build -t ai-cicd-nodeapp:local .
docker run --rm -p 3000:3000 ai-cicd-nodeapp:local
```

The runtime image:

- Uses a multi-stage build
- Runs as a non-root user
- Enables a container health check
- Removes npm and package-manager binaries from the runtime stage
- Disables privilege escalation through the Kubernetes security context

## Deploy Manually

Render the image placeholder and apply the manifests:

```bash
sed "s|REPLACE_IMAGE|<dockerhub-user>/ai-cicd-nodeapp:<tag>|g" k8s/deployment.yaml > /tmp/deployment.yaml

kubectl create namespace ai-cicd --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f /tmp/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml
```

Check the deployment:

```bash
kubectl get pods,svc,hpa -n ai-cicd
kubectl rollout status deployment/ai-cicd-nodeapp -n ai-cicd
```

## Security Behavior

Trivy scans the pushed image for HIGH and CRITICAL vulnerabilities. The scan uses:

- `--ignore-unfixed`
- `--severity HIGH,CRITICAL`
- `--exit-code 1`

Only images that pass the vulnerability gate proceed to Kubernetes deployment.

## Observability

- `/metrics` exposes Node.js process and HTTP request metrics.
- Configure Prometheus to scrape the application Service or `/metrics` endpoint.
- Grafana can visualize the scraped application metrics and Jenkins monitoring data.
- Jenkins retains up to 20 builds and archives pipeline logs and generated AI reports.

## Troubleshooting

| Problem | Check |
|---|---|
| `npm ci` fails | Confirm `app/package-lock.json` is committed and valid |
| Kaniko cannot push | Verify `dockerhub-creds` and Docker Hub access-token permissions |
| Trivy blocks deployment | Review the generated scan report and upgrade affected dependencies or base images |
| Kubernetes rollout times out | Check pod events, probes, image pull status, and container logs |
| No AI Slack report | Verify Ollama connectivity, `tinyllama`, and `slack-webhook` |
| HPA does not scale | Confirm `metrics-server` is installed and CPU metrics are available |

Useful Kubernetes commands:

```bash
kubectl get pods -n ai-cicd
kubectl describe pod <pod-name> -n ai-cicd
kubectl logs <pod-name> -n ai-cicd
kubectl get events -n ai-cicd --sort-by='.lastTimestamp'
```

## Author

**Kunal Jadhav**

- Portfolio: [kunalcloud.shop](https://kunalcloud.shop/)
- GitHub: [@devkunaljadhav](https://github.com/devkunaljadhav)
- LinkedIn: [Kunal Jadhav](https://www.linkedin.com/in/devkunaljadhav)
- Email: [kunaljadhav1625@gmail.com](mailto:kunaljadhav1625@gmail.com)

## License

This project is licensed under the [MIT License](LICENSE). It is available for learning, demonstrations, and educational use.
