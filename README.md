# MyApp — DevOps Final Exam

A sample Node.js Express application with a CI/CD pipeline that runs unit tests
and deploys to three targets: a **target VM** (systemd service), a **Docker VM**
(container), and **Kubernetes** (a pod named `myapp`).

## Files

| File | Purpose |
|------|---------|
| `index.js` | Express app, listens on port 4444 |
| `index.test.js` | Unit test using Node's built-in test runner |
| `Dockerfile` | Builds the container image |
| `k8s-myapp.yaml` | Kubernetes Pod (named `myapp`) + Service |
| `package.json` | Dependencies and `npm test` script |
| `.github/workflows/deploy.yml` | GitHub Actions CI/CD pipeline |

## Pipeline stages

1. **test** — installs `express`, runs `node --test`
2. **deploy-target** — installs Node 24 on the target VM, copies `index.js` +
   `node_modules`, creates and starts a `myapp` systemd service
3. **deploy-docker** — builds the image, ships it to the docker VM, runs it as
   a container exposing port 4444
4. **deploy-kubernetes** — imports the image into containerd via `ctr`, applies
   the manifest, waits for the `myapp` pod to be Ready

`deploy-target`, `deploy-docker`, and `deploy-kubernetes` all run in parallel
after `test` passes.

## Required GitHub Secrets

Set these under **Settings → Secrets and variables → Actions → New repository secret**:

| Secret | Value |
|--------|-------|
| `SSH_PRIVATE_KEY` | Contents of your private key (`id_ed25519`) that the VMs trust |
| `SSH_USER` | SSH username on the VMs (e.g. `laborant`) |
| `TARGET_HOST` | Hostname/IP of the target VM |
| `DOCKER_HOST` | Hostname/IP of the docker VM |
| `KUBERNETES_HOST` | Hostname/IP of the kubernetes VM |

> The iximiuz lab VMs are ephemeral and only reachable from inside the lab, so
> GitHub's cloud runners can't SSH to them directly. This workflow is the
> portfolio/reference version of the pipeline. To actually run it against live
> infrastructure you'd point the host secrets at publicly reachable machines (or
> use a self-hosted runner inside the lab network).

## Local commands

```bash
npm install express   # install dependency
npm test              # run unit tests (node --test)
node index.js         # run the app on :4444
docker build -t myapp:latest .   # build image
```

## Verifying deployments

```bash
# target VM
systemctl status myapp && curl localhost:4444

# docker VM
docker ps && curl localhost:4444

# kubernetes
kubectl get pods            # should show: myapp  1/1  Running
```
