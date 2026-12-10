# Task Session 3 & 4: MySQL Read Replicas, RBAC, NetworkPolicy & Helm

This is my solution to Task Session 3 & 4 of the MLOps MENA Kubernetes course ([task description](https://github.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/tree/master/task-session-3)).

The Task 2 guestbook grows: MySQL is split into one write server (`mysql-write`) and two read servers (`mysql-read`) that copy every change from it (GTID replication). The `task3` app sends writes and reads to different Services. A new cluster user `dev-user` with rights only in `webapp-stack` installs everything as one Helm chart, and a NetworkPolicy lets only the app (and the MySQL servers themselves, for replication) reach port 3306.

## Environment

Same cluster as Tasks 1 and 2, not minikube, so a few steps are different from the task.

| Item | Value |
|---|---|
| Cluster | kubeadm on 3 KVM VMs running Debian 13 |
| Nodes | `k8s-cp` (control plane), `k8s-w1`, `k8s-w2` (workers) |
| Kubernetes | v1.35.10 |
| Container runtime | containerd 1.7 |
| CNI | Calico v3.33.0 (enforces NetworkPolicies) |
| Ingress controller | ingress-nginx v1.15.1 |
| Helm | v3.22.2 |

What I changed because of that:

- The admin context is `kubernetes-admin@kubernetes`, not `minikube`.
- The PV is pinned to `k8s-w1` instead of `minikube-m02` (it's a value in the chart: `storage.pv.node`).
- No `minikube image load`: I imported the images into containerd on both workers, like in Task 2.
- No `~/.minikube/ca.crt`: I took the cluster CA from the admin kubeconfig.
- No `minikube ssh`: I used `kubectl debug node/k8s-w1` to look at the hostPath folder.
- Port 8080 is used on my laptop, so I used 8081 like in Tasks 1 and 2.
- I didn't delete the Task 2 MySQL data. I moved it to `/data/webapp-mysql-task2`, so the write server still starts empty but I can go back.

## Files

| File | Content |
|---|---|
| [`rbac.yaml`](rbac.yaml) | Role `webapp-developer`, RoleBinding `webapp-developer-binding`, ClusterRole `pv-manager`, ClusterRoleBinding `pv-manager-binding` (applied by the admin) |
| [`user/csr.yaml`](user/csr.yaml) | CertificateSigningRequest `dev-user` |
| `user/dev-user.csr`, `user/dev-user.crt`, `user/ca.crt` | Signing request, signed certificate, cluster CA. The private key `dev-user.key` is git-ignored |
| [`webapp-stack/`](webapp-stack/) | The Helm chart |
| [`webapp-stack/values.yaml`](webapp-stack/values.yaml) | Replicas, images, passwords, PV/PVC size, PV node |
| [`webapp-stack/templates/secret.yaml`](webapp-stack/templates/secret.yaml) | Secret `mysql-secret` (+ `replication-password`) |
| [`webapp-stack/templates/configmap.yaml`](webapp-stack/templates/configmap.yaml) | ConfigMap `webapp-config` (`MYSQL_WRITE_HOST`, `MYSQL_READ_HOST`, no `MYSQL_HOST`) |
| [`webapp-stack/templates/pv-pvc.yaml`](webapp-stack/templates/pv-pvc.yaml) | PV `mysql-pv` and PVC `mysql-pvc` |
| [`webapp-stack/templates/mysql-write.yaml`](webapp-stack/templates/mysql-write.yaml) | Deployment and Service `mysql-write` |
| [`webapp-stack/templates/mysql-read.yaml`](webapp-stack/templates/mysql-read.yaml) | Deployment and Service `mysql-read` |
| [`webapp-stack/templates/webapp.yaml`](webapp-stack/templates/webapp.yaml) | Deployment and Service `webapp-api` |
| [`webapp-stack/templates/networkpolicy.yaml`](webapp-stack/templates/networkpolicy.yaml) | NetworkPolicy `mysql-allow-app` |
| [`webapp-stack/templates/ingress.yaml`](webapp-stack/templates/ingress.yaml) | Ingress `webapp-ingress` |
| [`webapp/`](webapp/), [`mysql/`](mysql/) | The provided `task3` app and MySQL image, not changed |
| [`images/`](images/) | Screenshots |

Steps 6–11 of the task say to write plain YAML files first and copy them into the chart in step 12. I wrote them straight into `webapp-stack/templates/`, starting from my Task 2 files, and tested them with `helm template ... | kubectl apply --dry-run=server -f -`. So the templates are those files.

## Deploy

### 1. Prepare the cluster (admin)

The VMs were stopped, so I started them (`virsh start` for each one) and waited for the 3 nodes to be `Ready`. Then I removed the Task 2 objects, because Helm can't take over objects it didn't create:

```bash
kubectl config use-context kubernetes-admin@kubernetes
kubectl delete -n webapp-stack ingress/webapp-ingress \
  deploy/webapp-api deploy/mysql svc/webapp-api svc/mysql \
  configmap/webapp-config secret/mysql-secret pvc/mysql-pvc
kubectl delete pv mysql-pv
# move the old data away instead of rm -rf, the write server must start on an empty folder
kubectl debug node/k8s-w1 --profile=sysadmin --image=busybox:1.36 -- sleep 3600
kubectl exec node-debugger-k8s-w1-<id> -- chroot /host sh -c 'mv /data/webapp-mysql /data/webapp-mysql-task2'
```

![Task 2 objects removed](images/01-cleanup-task2.png)

### 2. Build the `task3` images and get them onto the workers

```bash
docker build -t webapp-api:task3 ./webapp
docker build -t webapp-mysql:task3 ./mysql
docker save webapp-api:task3 webapp-mysql:task3 -o task3-images.tar
```

Then the same import as in Task 2, with one `kubectl debug node` Pod per worker:

```bash
for p in $(kubectl get pods -o name | grep node-debugger | cut -d/ -f2); do
  kubectl cp task3-images.tar $p:/host/tmp/task3-images.tar
  kubectl exec $p -- chroot /host sh -c 'ctr -n k8s.io images import /tmp/task3-images.tar && rm /tmp/task3-images.tar'
done
kubectl delete $(kubectl get pods -o name | grep node-debugger)
```

The `task2` images stay next to the `task3` ones, so I can always go back.

![task2 and task3 images on both workers](images/02-images-loaded.png)

### 3. Create the user `dev-user` (admin)

```bash
openssl genrsa -out user/dev-user.key 2048
openssl req -new -key user/dev-user.key -out user/dev-user.csr -subj "/CN=dev-user/O=webapp-devs"
base64 < user/dev-user.csr | tr -d '\n'        # goes into spec.request of user/csr.yaml
kubectl apply -f user/csr.yaml
kubectl certificate approve dev-user
kubectl get csr dev-user -o jsonpath='{.status.certificate}' | base64 -d > user/dev-user.crt
```

`CN=dev-user` is the user name and `O=webapp-devs` is the group. Kubernetes has no user object: anyone with a certificate signed by the cluster CA is a user.

![CSR approved and certificate saved](images/03-dev-user-csr.png)

### 4. Give the user rights (admin)

```bash
kubectl apply -f rbac.yaml
kubectl auth can-i create deployments -n webapp-stack --as dev-user   # yes
kubectl auth can-i create persistentvolumes --as dev-user              # yes
kubectl auth can-i get nodes --as dev-user                             # no
```

- The Role covers everything the chart creates, plus `pods/exec`, `pods/log`, `pods/portforward` for debugging. It includes `secrets` because Helm stores each release as a Secret.
- PVs have no namespace, so a Role can't give rights on them. That's the ClusterRole `pv-manager`.
- `kubectl api-resources` shows two `networkpolicies`: Calico's (`crd.projectcalico.org`) and the Kubernetes one (`networking.k8s.io`). The Role names the second.

![RBAC applied and checked with --as](images/04-rbac.png)

### 5. Add the user to my kubeconfig

```bash
kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > user/ca.crt
kubectl config set-cluster k8s-lab --server=https://192.168.122.10:6443 --certificate-authority=user/ca.crt --embed-certs=true
kubectl config set-credentials dev-user --client-certificate=user/dev-user.crt --client-key=user/dev-user.key --embed-certs=true
kubectl config set-context dev-user@k8s-lab --cluster=k8s-lab --user=dev-user --namespace=webapp-stack
kubectl config use-context dev-user@k8s-lab
```

From here on I worked as `dev-user`. Admin commands use `--context kubernetes-admin@kubernetes`.

![dev-user context, whoami, nodes forbidden](images/05-kubeconfig.png)

### 6. The Helm chart

```bash
helm create webapp-stack     # then I deleted all sample templates, _helpers.tpl and charts/
helm lint webapp-stack
helm template webapp webapp-stack -n webapp-stack
```

The chart:

- **Secret**: Task 2 keys + `replication-password`. The values come from `values.yaml` with `| quote`.
- **ConfigMap**: `MYSQL_HOST` removed, `MYSQL_WRITE_HOST: mysql-write` and `MYSQL_READ_HOST: mysql-read` added. `MYSQL_PORT: "3306"` stays.
- **PV/PVC**: as in Task 2, sizes and node from the values. The 3 MySQL Pods share this one hostPath folder, so `nodeAffinity` puts all of them on `k8s-w1`. `ReadWriteOnce` allows this, because it means one *node*, not one Pod.
- **`mysql-write`**: the Task 2 `mysql` Deployment renamed, labels `app: mysql, role: write` in the Pod, the selector and the Service selector, `MYSQL_ROLE=source`, and the volume mounted with `subPath: write`.
- **`mysql-read`**: 2 replicas, `MYSQL_ROLE=replica`, `MYSQL_SOURCE_HOST=mysql-write`, no `APP_DB_*`. `POD_NAME` and `POD_IP` come from the Downward API, and the volume is mounted with `subPathExpr: read/$(POD_NAME)`, so each Pod gets its own folder.
- **`webapp-api`**: only the image changed. `envFrom` already gives it the new ConfigMap keys.
- **NetworkPolicy `mysql-allow-app`**: selects `app: mysql`, allows TCP 3306 from `app: webapp-api` OR from `app: mysql` (two items under one `from:`).
- **Ingress**: unchanged from Task 2.

| Value | Default |
|---|---|
| `app.replicaCount` / `mysql.write.replicaCount` / `mysql.read.replicaCount` | `2` / `1` / `2` |
| `app.image`, `mysql.write.image`, `mysql.read.image` | `webapp-api:task3`, `webapp-mysql:task3`, `webapp-mysql:task3` |
| `storage.pv.size` / `storage.pvc.size` | `2Gi` / `2Gi` |
| `storage.pv.node` / `storage.pv.hostPath` | `k8s-w1` / `/data/webapp-mysql` |
| `mysql.auth.*` | the passwords from the task |

![helm lint and helm template](images/06-helm-lint-template.png)

### 7. Install the chart as `dev-user`

```bash
kubectl config current-context        # dev-user@k8s-lab
helm install webapp ./webapp-stack -n webapp-stack
```

![helm install](images/07-helm-install.png)

All 5 Pods were ready after about 13 s, and all MySQL Pods are on `k8s-w1`. Each replica's first connection to `mysql-write` failed because the write server was still initializing. The replica retried 10 s later and connected (`Starting GTID-based replication`), with no restart:

![release, Pods and replication log](images/08-release-pods.png)

Then the Ingress, from the admin context, because `dev-user` has no rights in `ingress-nginx`:

```bash
kubectl --context kubernetes-admin@kubernetes port-forward -n ingress-nginx svc/ingress-nginx-controller 8081:80
```

![port-forward](images/13-port-forward.png)

The app at <http://localhost:8081>: write server read-write, read server read-only:

![guestbook page](images/18-browser.png)

## Verification

All checks run as `dev-user`, except check 7 (admin).

| # | Check | Command | Result | Screenshot |
|---|---|---|---|---|
| 1 | Identity | `kubectl auth whoami` | `dev-user`, groups `webapp-devs`, `system:authenticated` | [09](images/09-verify-rbac.png) |
| 2 | Rights inside | `kubectl auth can-i create ingresses -n webapp-stack`, `kubectl auth can-i create persistentvolumes` | `yes`, `yes` | [09](images/09-verify-rbac.png) |
| 3 | No rights outside | `kubectl get nodes` (and `kubectl get pods -n kube-system`) | `Forbidden` | [09](images/09-verify-rbac.png) |
| 4 | Release | `helm list -n webapp-stack` | `webapp`, `deployed`, chart `webapp-stack-0.1.0`, app version `task3` | [10](images/10-verify-objects.png) |
| 5 | Objects | `kubectl get deploy,svc,pvc,secret,configmap,ingress,networkpolicy -n webapp-stack` | 3 Deployments, 3 Services, `mysql-pvc`, `mysql-secret` (4 keys), `webapp-config`, `webapp-ingress`, `mysql-allow-app`, and Helm's `sh.helm.release.v1.webapp.v1` | [10](images/10-verify-objects.png) |
| 6 | Replicas and images | `kubectl get deploy -n webapp-stack -o wide` | `webapp-api 2/2`, `mysql-write 1/1`, `mysql-read 2/2`, all `task3` | [10](images/10-verify-objects.png) |
| 7 | Folders (admin) | `kubectl debug node/k8s-w1 ...`, then `ls /host/data/webapp-mysql /host/data/webapp-mysql/read` | `read write`, and one folder per read Pod | [11](images/11-verify-folders.png) |
| 8 | Replication | `kubectl exec -n webapp-stack deploy/mysql-read -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SHOW REPLICA STATUS\G"'` | `Source_Host: mysql-write`, `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes`, `Auto_Position: 1` | [12](images/12-verify-replication.png) |
| 9 | Read-only replica | `... -e "CREATE DATABASE test"` on `deploy/mysql-read` | `ERROR 1290 ... --super-read-only` | [12](images/12-verify-replication.png) |
| 10 | App config | `kubectl exec -n webapp-stack deploy/webapp-api -- env` | `MYSQL_WRITE_HOST=mysql-write`, `MYSQL_READ_HOST=mysql-read`, no `MYSQL_HOST` | [12](images/12-verify-replication.png) |
| 11 | App info | `curl localhost:8081/api/info` | `"version": "task3"`, `write_db` `read_only: 0`, `read_db` `read_only: 1`; the app Pod and the read server change between calls | [14](images/14-verify-api.png) |
| 12 | Write / read | `curl -X POST localhost:8081/api/messages -H "Content-Type: application/json" -d '{"author":"student","content":"hello"}'`, then `curl localhost:8081/api/messages` | `"written_to": "mysql-write-..."`, then my message with `"served_by": "mysql-read-..."` | [14](images/14-verify-api.png) |
| 13 | App reaches MySQL | `kubectl exec -n webapp-stack deploy/webapp-api -- python -c "import socket; socket.create_connection(('mysql-write', 3306), 3); print('connected')"` | `connected` (also to `mysql-read`) | [15](images/15-verify-networkpolicy.png) |
| 14 | Others blocked | `kubectl run nettest -n webapp-stack --rm -i --restart=Never --image=busybox:1.36 -- nc -zv -w 3 mysql-write 3306` | `Connection timed out`. The same test Pod reaches `webapp-api:80`, so only MySQL is blocked | [15](images/15-verify-networkpolicy.png) |
| 15 | Helm values | `helm upgrade webapp ./webapp-stack -n webapp-stack --set app.replicaCount=3`, then `kubectl get deploy webapp-api` | `3/3`; after `helm rollback webapp 1` back to `2/2`, revision 3 = "Rollback to 1" | [16](images/16-verify-helm-upgrade.png) |

![checks 1-3](images/09-verify-rbac.png)

![checks 4-6](images/10-verify-objects.png)

![check 7](images/11-verify-folders.png)

![checks 8-10](images/12-verify-replication.png)

![checks 11-12](images/14-verify-api.png)

![checks 13-14](images/15-verify-networkpolicy.png)

![check 15](images/16-verify-helm-upgrade.png)

## Extra: replacing a read replica

I deleted one read Pod to see what happens. The new Pod has a new name, so `subPathExpr` gives it a new, empty folder. MySQL initializes it as a replica, and GTID auto-positioning copies everything from `mysql-write` again: the new Pod had all 3 messages after a few seconds. The old Pod's folder (`...-bjhtp`) stays on the node and is never used again:

![replica replaced](images/17-replica-replaced.png)

This is fine for a lab, but it's the reason databases normally use a **StatefulSet**: stable Pod names (`mysql-read-0`, `mysql-read-1`) and one PVC per Pod, so a restarted replica gets its own data back.

## Problems I hit

### 1. The certificate didn't match the key

I ran `openssl genrsa` a second time after the CSR was signed, which overwrote `dev-user.key`. The cert from the cluster was then for a key I no longer had, and kubectl refuses such a pair (`tls: private key does not match public key`). You can check that a cert and key belong together by comparing their public keys:

```bash
openssl x509 -in user/dev-user.crt -noout -pubkey | md5sum
openssl pkey -in user/dev-user.key -pubout | md5sum     # must print the same hash
```

The fix was to delete the CSR (`kubectl delete csr dev-user`) and do step 3 again in order.

### 2. `helm create` on an existing chart overwrites it

I ran `helm create webapp-stack` again after I had written my templates. It doesn't refuse: it overwrites `Chart.yaml`, `values.yaml`, `templates/ingress.yaml` and `NOTES.txt` and puts the sample templates back. My first `helm install` then failed with `nil pointer evaluating interface {}.replicaCount`, because the sample `values.yaml` has no `app:` key. Nothing was installed, since Helm renders everything before creating anything. I restored my files and checked that `helm template` gave exactly the same output as before.

### 3. `kubectl get all` is Forbidden for `dev-user`

`all` also means statefulsets, daemonsets, jobs, cronjobs, HPAs and replicationcontrollers, and the Role doesn't allow those. That's why the task's check 5 lists the resource types one by one.

### 4. `kubectl debug node` has no `--rm`

So I can't run a one-off command on a node and have the Pod deleted after it. Same as in Task 2: start the debug Pod with `sleep`, `kubectl exec` into it, delete it at the end. The debug Pods run in the `default` namespace, so `dev-user` can't do this. It's an admin step.

### 5. Replica `Error connecting to source` in the log

This one is expected. The read Pods start at the same time as `mysql-write`, and their first connection fails while the write server is still initializing. The replica retries every 10 s (`SOURCE_CONNECT_RETRY=10` in the image's init script) and connected on the second try, with no Pod restart.
