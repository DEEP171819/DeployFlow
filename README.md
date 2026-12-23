# DeployFlow

DeployFlow is a Node.js dashboard and Jenkins pipeline for deploying applications from Git to Kubernetes. Choose a repository, branch and optional service directory, then follow the build through container publishing and Kubernetes rollout verification.

The dashboard and the deployment pipeline run separately. You can start the dashboard locally without a cluster. A full deployment requires Jenkins, Docker Hub and a configured Kubernetes cluster.

## Architecture

```mermaid
flowchart TD
  UI[Web dashboard] --> API[Express API]
  API -->|Trigger parameterized build| J[Jenkins]
  J --> A[Check out Git branch and validate service path]
  A --> B[Analyze project and install dependencies]
  B --> C[Run applicable builds and tests]
  C --> D[Prepare Dockerfiles and build images]
  D --> R[Push images to Docker Hub]
  R --> K[Generate and apply Kubernetes manifests]
  K --> V[Inspect resources and verify rollout]
  V --> S[Deployment summary]
  API -->|Request build history and logs| J
```

## How a deployment works

The `Jenkinsfile` defines 13 stages. The table groups them by purpose.

| Stages | What happens |
| --- | --- |
| 1–2 · Checkout and path validation | Check out the selected branch. Use the repository root or validate a service directory, rejecting absolute paths and parent-directory traversal. |
| 3–5 · Analysis, dependencies and tests | Run `services/project-analyzer.js`, install dependencies and run applicable build and test commands. Missing or placeholder npm tests may be skipped. |
| 6–8 · Container publishing | Prepare Dockerfiles, build images and push them to Docker Hub using Jenkins credentials. |
| 9–10 · Kubernetes deployment | Prepare manifests and apply the generated resources with `kubectl`. |
| 11–13 · Verification and summary | Inspect pods and services, wait up to 120 seconds for deployment rollout, inspect resources and summarize the deployment. |

A successful rollout indicates that Kubernetes completed the update. It does not establish that every application feature works. Test the deployed application's own endpoints separately.

## Run the dashboard locally

Use Git, Node.js and npm. The repository Dockerfile uses Node.js 22. The commands below use PowerShell.

```powershell
git clone https://github.com/DEEP171819/DeployFlow.git
cd DeployFlow
npm install
$env:JWT_SECRET = node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
npm start
```

Open [the dashboard](http://localhost:3000) and check [the health endpoint](http://localhost:3000/api/health). The example generates a temporary signing secret for the current shell. For persistent environments, provide a stable secret through a secret manager.

For a containerized dashboard, run the following instead of `npm start` from the same shell:

```powershell
docker build -t deployflow-dashboard .
docker run --rm -p 127.0.0.1:3000:3000 -e JWT_SECRET deployflow-dashboard
```

These commands start the dashboard only. They do not provision Jenkins or Kubernetes.

## Connect Jenkins and Kubernetes

1. Configure a Jenkins pipeline job named `DeployFlow-CI-CD` using this repository's `Jenkinsfile`. The pipeline expects DeployFlow's own scripts in the workspace and checks out the target application separately under `app/`.
2. Use a Windows agent with Git, Node.js, npm, Docker and `kubectl` available to the Jenkins account. The pipeline uses `bat` and Windows paths. If agents vary, restrict the job to a compatible agent.
3. Add a Docker Hub username and token to Jenkins under credential ID `dockerhub-credentials`. Set `DOCKER_USERNAME` in `Jenkinsfile` to a namespace the account can publish to.
4. Give the agent a Kubernetes context with limited permissions for a test environment. Check `kubectl config current-context` before triggering a deployment.
5. Configure the dashboard process with `JENKINS_USER` and `JENKINS_API_TOKEN`, then restart it. For Docker, pass those environment variables into the container as well.
6. Confirm the dashboard can reach Jenkins. `server.js` currently uses `http://host.docker.internal:8080`. If the hostname does not resolve from your runtime, change `JENKINS_URL` in `server.js` to a reachable address. It is not currently an environment variable.

Start with a trusted sample repository and a non-production cluster. Check the Jenkins console for skipped tests, confirm the image was published, and verify the deployed service responds.

## API reference

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/api/auth/signup`, `/api/auth/login` | Register or sign in |
| GET | `/api/health` | Check the dashboard server |
| GET | `/api/build/status`, `/api/build/history` | Inspect Jenkins builds |
| GET | `/api/deployment/status` | Read deployment status |
| GET, POST | `/api/applications` | List or register applications |
| GET | `/api/applications/:appId/history`, `/api/applications/:appId/logs` | Review a specific application's history or logs |
| POST | `/api/applications/:appId/deploy`, `/api/applications/:appId/rollback` | Request deployment or rollback |

## Tests

Run `npm test` from the DeployFlow repository to launch Jest. This is separate from the pipeline's tests for a target application. Check the test count as well as the exit status: a green pipeline can include skipped tests.

## Security and limitations

- Run only trusted repositories on an isolated agent. A build can execute repository-controlled scripts with the agent's permissions.
- The pipeline accepts `ENV_VARS` and `SECRETS` as text parameters. Do not place real secrets in these fields. Use credential references and a secret manager before handling sensitive workloads.
- Keep Jenkins tokens and JWT signing keys out of Git, screenshots and logs. Use HTTPS for Jenkins traffic outside a trusted local setup.
- The Jenkins address, job name and Docker Hub namespace are specific to the original setup. Review them before deploying elsewhere.
