Make sure to complete the prerequisite list on the home wiki.
#
Diagram I should of started with:
![image](https://user-images.githubusercontent.com/37284476/201502950-6c661e01-b8bc-4cd2-8420-5c519003293e.png)
#
My masters have a second NIC which I mention in the video. This is optional and I only fool around with it at the end.

#
[We are setting up a homelab similar to Techno Tim](https://www.youtube.com/watch?v=UoOcLXfa8EU)
- Database part starts at 268s: https://www.youtube.com/watch?v=UoOcLXfa8EU&t=268s
#
https://linuxize.com/post/how-to-enable-ssh-on-raspberry-pi/
- On a new Raspbian OS Lite install ssh isn't enabled yet: `sudo systemctl enable ssh`
#
Then: `sudo systemctl start ssh` - fixed from video
- It is recommended to use ssh keys over passwords.
```
sudo apt update
sudo apt install mariadb-server-10.5 -y
sudo mysql_secure_installation
sudo mysql -u root
CREATE DATABASE `k3s`;
GRANT ALL PRIVILEGES ON `k3s`.* TO 'rancher'@'%' IDENTIFIED BY 'K3S@Passw0rd';
FLUSH PRIVILEGES;
exit
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
#bind-address            = 127.0.0.1
sudo /etc/init.d/mysql restart
exit
```
Updated live during the video.
#
put the below commands into MySQL window to add more tolerance for errors. This at one point was a security feature.
```
SET GLOBAL max_connect_errors=10000;
set global max_connections = 200;
```
check veritable using command-
```
show variables like "max_connections";
show variables like "max_connect_errors";
```
if you get locked out
```
FLUSH HOSTS;
```
#
For us database on: 192.168.0.133
- 192.168.0.25:6443 point to:
```
load_module /usr/lib/nginx/modules/ngx_stream_module.so;

events {}

stream {
  upstream k3s_servers {
    server 192.168.0.80:6443;
    server 192.168.0.110:6443;
  }

  server {
    listen 6443;
    proxy_pass k3s_servers;
  }
}
```
resume
```
sudo nginx -s reload
sudo systemctl restart nginx
sudo systemctl status nginx
exit
```
#
https://youtu.be/UoOcLXfa8EU?t=450
#
Check: `kubeVersion: < 1.25.0-0`
- https://github.com/rancher/rancher/blob/release/v2.7/chart/Chart.yaml
#
```
export K3S_DATASTORE_ENDPOINT='mysql://rancher:K3S@Passw0rd@tcp(192.168.0.133:3306)/k3s'
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.24.7+k3s1 sh -s - server --node-taint CriticalAddonsOnly=true:NoExecute --tls-san 192.168.0.25
sudo cat /var/lib/rancher/k3s/server/token
```
~~Below: `K3S_URL=https://192.168.0.25:6443` would of worked too I think instead of `--tls-san 192.168.0.25`~~ - sticking with what works for now, I know that command is for worker nodes though so will use it there.
```
export K3S_DATASTORE_ENDPOINT='mysql://rancher:K3S@Passw0rd@tcp(192.168.0.133:3306)/k3s'
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.24.7+k3s1 sh -s - server --node-taint CriticalAddonsOnly=true:NoExecute --token=K101d3b72ab3e3bf4ea31cbd63bcc11782f2ab53ca5834e4bbce4fee81953b2f06b::server:65eed01eb37628dd20d962c601b57fc4 --tls-san 192.168.0.25
```
Database Details:
```
192.168.0.133:3306
rancher
K3S@Passw0rd
table: k3s
```
#
Node token was same as server token: `sudo cat /var/lib/rancher/k3s/server/node-token` same as `sudo cat /var/lib/rancher/k3s/server/token`
- out load balancer is: 192.168.0.25, there is some question of whether we need to have the port here, I believe my testing says yes.
```
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.24.7+k3s1 K3S_URL=https://192.168.0.25:6443 K3S_TOKEN=K107411adbb3ec3f90b5b898dd50b312f464b08590891cd935ae640fde7d5bc7ead::server:6192d390a09c5f66d287a1357cfa746e sh -
```
#
```
sudo cat /etc/rancher/k3s/k3s.yaml
sudo nano ~/.kube/config
#server: https://192.168.0.25:6443 not 127.0.0.1
```
![image](https://user-images.githubusercontent.com/37284476/200751470-b18acd91-2673-436d-a34d-f92dee838f96.png)
#
Setup kubectl if you don't have: i use windows 10 linux subsystem, other guides will exaplain this more
```
sudo apt update
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client --output=yaml
sudo apt-get install -y apt-transport-https ca-certificates curl
#sudo cat /etc/rancher/k3s/k3s.yaml
#exit
#mkdir .kube
#sudo nano ~/.kube/config
```
`nano dashboard.admin-user.yml`

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
```

`nano dashboard.admin-user-role.yml`

```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
```
#
`kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml`
#
```
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
```
### Did these in a few orders until we were all set.
```
kubectl create -f dashboard.admin-user.yml -f dashboard.admin-user-role.yml
kubectl -n kubernetes-dashboard create token admin-user
kubectl proxy
```
above gave errors in the video so I went back and did the recommended.
- `kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml`
- find the right one: https://github.com/kubernetes/dashboard/releases
#
visit here when ready:
- http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
# Part Two
```
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
```
#
cert manager
- https://cert-manager.io/docs/installation/
- https://ranchermanager.docs.rancher.com/v2.5/pages-for-subheaders/install-upgrade-on-a-kubernetes-cluster#4-install-cert-manager
#
Some ambiguity in the docs below is what I ran.
ref: https://docs.ranchermanager.rancher.io/v2.5/pages-for-subheaders/install-upgrade-on-a-kubernetes-cluster and https://artifacthub.io/packages/helm/rancher-stable/rancher
```
helm upgrade --install rancher rancher-stable/rancher \
   --namespace cattle-system \
   --set hostname=rancher.localhost \
   --set proxy=http://${proxy_host} \
   --set noProxy=127.0.0.0/8\\,10.0.0.0/8\\,cattle-system.svc\\,172.16.0.0/12\\,192.168.0.0/16\\,.svc\\,.cluster.local
```
```
echo https://rancher.localhost/dashboard/?setup=$(kubectl get secret --namespace cattle-system bootstrap-secret -o go-template='{{.data.bootstrapPassword|base64decode}}')
```

To get just the bootstrap password on its own, run:

```
kubectl get secret --namespace cattle-system bootstrap-secret -o go-template='{{.data.bootstrapPassword|base64decode}}{{ "\n" }}'
```
#
Windows
```
C:\Windows\System32\drivers\etc
ipconfig /flushdns
```
if have vscode: `code C:\Windows\System32\drivers\etc\hosts`
# FAQ
**Issue 1:** https://github.com/communityus-llc/100-days-of-homelab-site/issues/1
```
Forgot to swap out the token also didn't have `--token` had node version of the variable.
FIX: Either create new db table or login to db and remove it.
```
**Issue 2:** 509 certificate error, 10+ database errors
```
We haven't tweaked mariadb to be tolerant of these errors. For now run:
sudo mysqladmin flush-hosts
```
**Issue 3:** Failed to find memory cgroup, you may need to add "cgroup_memory=1 cgroup_enable=memory" to your linux cmdline (/boot/cmdline.txt on a Raspberry Pi)
```
N/A - maybe in issues
```
**Issue 4:** Uninstall and drop database.
```
DROP DATABASE 'k3s'
//use with care
```
# Ref
```
journalctl -xe
sudo k3s kubectl get node
```
Different versions of mariadb:
```
Note, selecting 'mariadb-server-core-5.5' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-5.1' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-5.2' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-5.3' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-5.5' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-core-10.0' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-core-10.1' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-core-10.2' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-core-10.3' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-core-10.4' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-core-10.5' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-10.0' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-10.1' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-10.2' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-10.3' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-10.4' for glob 'mariadb-server-*'
Note, selecting 'mariadb-server-10.5' for glob 'mariadb-server-*'
```