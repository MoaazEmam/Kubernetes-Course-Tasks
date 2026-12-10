# Task Session 5: Probes, Rolling Updates, PodDisruptionBudget & Argo CD

This is my solution to Task Session 5 of the MLOps MENA Kubernetes course ([task description](https://github.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/tree/master/task-session-5)).

**GitOps repository: <https://github.com/MoaazEmam/webapp-gitops>**

The Task 3 chart gets startup/liveness/readiness probes, a zero-downtime rolling update with a `preStop` hook, and a PodDisruptionBudget. It moved into the public repo `webapp-gitops`, and Argo CD deploys it from there: a `git push` is a release, a manual change in the cluster is reverted, and `git revert` is the rollback. I released `webapp-api:task5`, rolled it back and released it again while a client called the app every half second, then drained a node. Over about 900 calls in total, **not one failed**.

## Environment

Same kubeadm cluster as Tasks 1–3, not minikube.

| Item | Value |
|---|---|
| Cluster | kubeadm on 3 KVM VMs running Debian 13 |
| Nodes | `k8s-cp` (control plane), `k8s-w1`, `k8s-w2` (workers) |
| Kubernetes | v1.35.10 |
| CNI | Calico v3.33.0 |
| Ingress controller | ingress-nginx v1.15.1 |
| Helm | v3.22.2 |
| Argo CD | chart `argo/argo-cd` **10.20.9** (Argo CD v3.6.6) |

What I changed because of that:

- The admin context is `kubernetes-admin@kubernetes`, not `minikube`.
- No `minikube image load`: I imported `webapp-api:task5` into containerd on both workers, like in Tasks 2 and 3.
- No `minikube ssh`: I used `kubectl debug node/k8s-w1` to look at the MySQL folder.
- The MySQL data is pinned to `k8s-w1` (not `minikube-m02`), so I drained `k8s-w2`.
- Port 8080 is used on my laptop, so the app is on 8081 like in the earlier tasks.

## Files

| File | Content |
|---|---|
| [webapp-gitops](https://github.com/MoaazEmam/webapp-gitops) | The real repo Argo CD deploys from |
| [`chart-changes.diff`](chart-changes.diff) | Every change to the chart compared to my Task 3 chart |
| [`charts/webapp-stack/templates/webapp.yaml`](charts/webapp-stack/templates/webapp.yaml) | App: 3 probes, `RollingUpdate` 1/0, `terminationGracePeriodSeconds`, `preStop`, `APP_VERSION` |
| [`charts/webapp-stack/templates/mysql-write.yaml`](charts/webapp-stack/templates/mysql-write.yaml), [`mysql-read.yaml`](charts/webapp-stack/templates/mysql-read.yaml) | MySQL: startup + liveness (`mysqladmin ping`), readiness (`SELECT 1`) |
| [`charts/webapp-stack/templates/pdb.yaml`](charts/webapp-stack/templates/pdb.yaml) | PodDisruptionBudget `webapp-api` (new) |
| [`charts/webapp-stack/values.yaml`](charts/webapp-stack/values.yaml), [`Chart.yaml`](charts/webapp-stack/Chart.yaml) | `app.readinessPath`, `app.pdb.minAvailable`, default tag `task5`; chart version `0.2.0` |
| [`environments/dev/values.yaml`](environments/dev/values.yaml) | Only what differs for dev (tag and readiness path) |
| [`argocd/application.yaml`](argocd/application.yaml) | Argo CD Application `webapp` |
| [`webapp/`](webapp/) | The provided `task5` app, not changed |
| [`images/`](images/) | Screenshots |

The files here are copies from `webapp-gitops` at its last commit `23dce10`.

## Steps

### 1. Prepare the cluster and the `task5` image

The Task 3 release `webapp` was still running. I built the new image and imported it on both workers. `task2` and `task3` stay next to it, so I can roll back:

```bash
docker build -t webapp-api:task5 ./webapp
docker save webapp-api:task5 -o task5-images.tar
# then kubectl debug node/<worker> + ctr -n k8s.io images import, as in Task 2
```

![images on both workers](images/01-images-loaded.png)

### 2. Probes, rolling update, preStop, PDB

In the chart (full diff in [`chart-changes.diff`](chart-changes.diff)):

| Pod | Startup | Liveness | Readiness |
|---|---|---|---|
| `webapp-api` | `GET /health`, every 2 s, 30 tries (60 s) | `GET /health`, every 10 s, 3 failures | `GET {{ .Values.app.readinessPath }}`, every 5 s, 2 failures |
| `mysql-write`, `mysql-read` | `mysqladmin ping`, every 5 s, 36 tries (3 min) | `mysqladmin ping`, every 10 s | `mysql -e "SELECT 1"`, every 5 s |

- `/health` only says "the process is alive". `/ready` (new in `task5`) also checks that **both** MySQL servers answer. Liveness must never check the database, or a slow MySQL would restart every app Pod at once.
- The startup probe replaces Task 3's `initialDelaySeconds: 60` on MySQL: liveness starts as soon as MySQL is up, not after a fixed guess.
- The MySQL probes are `sh -c '... -p"$MYSQL_ROOT_PASSWORD"'`: `exec` doesn't run a shell, so the variable needs `sh -c`. `timeoutSeconds: 5`, because the default 1 s is too short for starting a `mysql` client.
- `readinessPath` is a value, because `task3` has no `/ready`. Dev starts on `task3` + `/health`, and the release switches both.
- `webapp-api`: `RollingUpdate` with `maxSurge: 1`, `maxUnavailable: 0`, `terminationGracePeriodSeconds: 30`, `preStop: sleep 5`, and `APP_VERSION` = the image tag.
- PDB `webapp-api`: `minAvailable: {{ .Values.app.pdb.minAvailable }}` (1).

```bash
helm lint charts/webapp-stack -f environments/dev/values.yaml
helm template webapp charts/webapp-stack -n webapp-stack -f environments/dev/values.yaml | kubectl apply --dry-run=server -f -
```

### 3. The GitOps repository

```text
webapp-gitops/
├── charts/webapp-stack/        the chart
├── environments/dev/values.yaml
└── argocd/application.yaml
```

`environments/dev/values.yaml` started on the old image, so the release is a real change:

```yaml
app:
  image:
    tag: task3
  readinessPath: /health #task3 has no /ready
```

```bash
git init -b main
git add charts environments README.md && git commit -m "webapp-stack chart, dev on task3"
gh repo create MoaazEmam/webapp-gitops --public
git remote add origin https://github.com/MoaazEmam/webapp-gitops.git
git push -u origin main
```

### 4. Remove the Task 3 release

Argo CD creates the same objects, and two tools must not own one object. The messages were in MySQL before, and after the uninstall the `write/` folder is still on `k8s-w1`. Only the PV *object* is deleted, not the hostPath folder:

```bash
helm uninstall webapp -n webapp-stack
```

![helm uninstall, data folder kept](images/02-helm-uninstall.png)

### 5. Install Argo CD

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd -n argocd --create-namespace --version 10.20.9
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

![Argo CD installed, pinned chart](images/03-argocd-install.png)

### 6. The Application

[`argocd/application.yaml`](argocd/application.yaml): repo `webapp-gitops`, branch `main`, path `charts/webapp-stack`, release name `webapp`, value file `../../environments/dev/values.yaml` (relative to the chart folder), destination `webapp-stack` in the same cluster, `automated: {prune: true, selfHeal: true}`.

```bash
git add argocd && git commit -m "argocd: Application webapp" && git push
kubectl apply -f argocd/application.yaml      # the last kubectl apply for the app
```

After about 1 minute the Application was `Synced` and `Healthy`, all 5 Pods were running, and `helm list` was empty: Argo CD renders the chart with `helm template` and applies it, so there is no Helm release.

![Application Synced and Healthy](images/04-application-synced.png)

The app ran `task3` again, and **the 3 Task 3 messages were back**: the new PV pointed to the same folder, and `mysql-write` found its data.

![task3 and the old messages](images/05-app-task3.png)

![Argo CD UI on task3](images/06-argocd-ui-task3.png)

### 7. Release `task5` through Git

In a second terminal, the loop from the task ran for 200 s:

```bash
while true; do curl -s -m 2 http://localhost:8081/api/info | grep -o '"version": *"[^"]*"' || echo FAILED; sleep 0.5; done
```

Then the release was one commit:

```bash
# environments/dev/values.yaml: tag: task5, readinessPath: /ready
git commit -am "release task5 to dev" && git push
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
kubectl get pods -n webapp-stack -l app=webapp-api -w
```

One new Pod at a time: the new Pod became `1/1` (its `/ready` answered), and only then did an old Pod go to `Terminating`. The old Pods took about 6 s to stop: the 5 s `preStop` sleep, then a fast shutdown on `SIGTERM`.

![release commit and pod watch](images/07-release-pods.png)

The loop: 28 × `task3`, 5 mixed lines (both versions were behind the Service for a moment), then only `task5`. **387 calls, 0 `FAILED`.**

![release loop, no FAILED](images/08-release-loop.png)

![Argo CD UI on task5, Synced and Healthy](images/09-argocd-ui-task5.png)

![Argo CD application tile](images/10-argocd-apps.png)

### 8. Self-heal

```bash
kubectl scale deploy webapp-api -n webapp-stack --replicas=5
kubectl get deploy webapp-api -n webapp-stack -w
```

The Deployment went to `2/5`, and **about 1 second later** back to `2/2`. The 3 extra Pods never became ready. The Argo CD events show it as a "Partial sync operation" to the same Git revision: nothing changed in Git, only the cluster was put back.

![self-heal](images/12-self-heal.png)

### 9. Rollback with `git revert`

I ran the loop again (150 s), reverted the release, then reverted the revert to be on `task5` for the rest:

```bash
git revert --no-edit HEAD && git push        # Revert "release task5 to dev"  -> task3 after ~12 s
git revert --no-edit HEAD && git push        # Reapply "release task5 to dev" -> task5 after ~9 s
git log --oneline
```

![git revert and reapply](images/13-git-revert.png)

The loop shows task5 → task3 → task5, again with **0 `FAILED` in 291 calls**:

![rollback loop](images/14-rollback-loop.png)

Argo CD's history has one entry per commit it deployed:

![Argo CD history](images/11-argocd-history.png)

### 10. Drain a node

One `webapp-api` Pod ran on `k8s-w2`, the other on `k8s-w1`. MySQL is pinned to `k8s-w1`, so I drained `k8s-w2` while a third loop ran (120 s):

```bash
kubectl get pdb webapp-api -n webapp-stack        # ALLOWED DISRUPTIONS 1
kubectl drain k8s-w2 --ignore-daemonsets --delete-emptydir-data
kubectl get pods -n webapp-stack -l app=webapp-api -o wide
kubectl uncordon k8s-w2
```

The app Pod on `k8s-w2` was evicted (allowed: 1 disruption), and the Deployment started a new one on `k8s-w1`. Both Pods ended up on `k8s-w1`, and after `uncordon` all nodes were `Ready` again. Pods don't move back by themselves.

![drain](images/15-drain.png)

**233 calls, 0 `FAILED`** during the drain:

![drain loop](images/16-drain-loop.png)

## Verification

All as admin.

| # | Check | Command | Result | Screenshot |
|---|---|---|---|---|
| 1 | Argo CD | `kubectl get pods -n argocd` | 7 Pods `Running` | [17](images/17-verify-1-8.png) |
| 2 | Application | `kubectl get application webapp -n argocd` | `Synced`, `Healthy` | [17](images/17-verify-1-8.png), [09](images/09-argocd-ui-task5.png) |
| 3 | No Helm release | `helm list -n webapp-stack` | empty | [17](images/17-verify-1-8.png) |
| 4 | App probes | `kubectl get deploy webapp-api -o jsonpath='{...readinessProbe.httpGet.path} {...livenessProbe.httpGet.path}'` | `/ready /health` | [17](images/17-verify-1-8.png) |
| 5 | MySQL probes | `kubectl describe deploy mysql-read -n webapp-stack \| grep -E "Liveness\|Readiness\|Startup"` | 3 `exec` probes | [17](images/17-verify-1-8.png) |
| 6 | Rollout settings | `kubectl get deploy webapp-api -o jsonpath='{.spec.strategy.rollingUpdate}'` | `{"maxSurge":1,"maxUnavailable":0}` | [17](images/17-verify-1-8.png) |
| 7 | preStop | `kubectl get deploy webapp-api -o jsonpath='{...lifecycle.preStop.exec.command}'` | `["sleep","5"]` | [17](images/17-verify-1-8.png) |
| 8 | Ready endpoint | `kubectl exec deploy/webapp-api -- python -c "...urlopen('http://localhost:8000/ready')..."` | `{"status":"ready"}` | [17](images/17-verify-1-8.png) |
| 9 | Version | `curl localhost:8081/api/info` | `"version": "task5"` | [18](images/18-verify-9-15.png) |
| 10 | Zero downtime | the loop during the release | 0 `FAILED` in 387 calls | [08](images/08-release-loop.png) |
| 11 | Self-heal | `kubectl scale ... --replicas=5`, wait 10 s, `kubectl get deploy webapp-api` | `2/2` | [18](images/18-verify-9-15.png), [12](images/12-self-heal.png) |
| 12 | Rollback in Git | `git log --oneline` | `release task5 to dev`, `Revert "release task5 to dev"`, `Reapply "release task5 to dev"` | [18](images/18-verify-9-15.png) |
| 13 | PDB | `kubectl get pdb webapp-api -n webapp-stack` | `MIN AVAILABLE 1`, `ALLOWED DISRUPTIONS 1` | [18](images/18-verify-9-15.png) |
| 14 | Drain | `kubectl get nodes` | all `Ready`, none `SchedulingDisabled` | [18](images/18-verify-9-15.png) |
| 15 | Data kept | `curl localhost:8081/api/messages` | my 3 messages from Task 3 | [18](images/18-verify-9-15.png) |

![checks 1-8](images/17-verify-1-8.png)

![checks 9-15](images/18-verify-9-15.png)

## Problems and things I noticed

### 1. `kubectl wait` printed `NotFound` after installing Argo CD

`kubectl wait --for=condition=ready pod --all -n argocd` listed all 7 Pods as ready, then `pods "argocd-redis-secret-init-..." not found`. That Pod belongs to a one-time Job of the chart: it created the Redis password and was deleted while `kubectl wait` was still looking at it. Nothing was wrong.

### 2. The Argo CD port-forward died with the drain

`argocd-server` ran on `k8s-w2`, so the drain evicted it. `kubectl port-forward` connects to one Pod, not to the Service, so the old forward was still listening on 8443 but led nowhere. Starting a new one failed with `address already in use` until I stopped the old one. The app loop wasn't affected, because the ingress-nginx controller runs on `k8s-w1`.

### 3. New read replicas, new folders

Under Argo CD the `mysql-read` Pods got new names (the probes changed the Pod template, so there's a new ReplicaSet). Each new name means a new empty folder (`subPathExpr: read/$(POD_NAME)`), and the replica copied everything from `mysql-write` again. That's why the messages came back on the read side too. The 3 folders of the Task 3 replicas are still on the node and never used again. A StatefulSet would fix that.

### 4. The rollback was the fastest step

Rolling back to `task3` didn't create a new ReplicaSet: the Deployment still had the old one (`webapp-api-85c644c7fc`, scaled to 0) and scaled it up again, with the same rolling update rules. The image was already on the nodes, so the new Pods were ready in a few seconds.
