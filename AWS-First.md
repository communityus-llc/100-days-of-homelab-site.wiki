`eksctl create cluster --name ethereal --version 1.24 --region us-east-1 --managed --nodegroup-name ng-1 --node-type t3a.medium --nodes 4 --nodes-min 2 --nodes-max 6`
- https://github.com/communityus-llc/100-days-of-homelab-site/wiki/Third
#
`kubectl create -f kubeapps.admin-user-role.yml`
#
kubectl get service nginx-ingress-nginx-controller --namespace=default