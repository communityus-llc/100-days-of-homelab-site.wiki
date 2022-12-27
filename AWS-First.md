`eksctl create cluster --name ethereal --version 1.24 --region us-east-1 --managed --nodegroup-name ng-1 --node-type t3a.medium --nodes 4 --nodes-min 2 --nodes-max 6`
- https://github.com/communityus-llc/100-days-of-homelab-site/wiki/Third
#
`kubectl create -f kubeapps.admin-user-role.yml`
#
`kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml`
#
`kubectl create -f dashboard.admin-user.yml -f dashboard.admin-user-role.yml`
#
`kubectl -n kubernetes-dashboard create token admin-user`
#
`kubectl proxy`
- http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
- http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/secret/default/kubeapps-operator-token?namespace=default
#
`kubectl port-forward -n kubeapps svc/kubeapps 8080:80`
#
gitlab: `packages/ops/configs/redis-values.yaml` and deploy with kubeapps
#
helm install -f ./packages/ops/configs/nginx-ingress-aws-values.yml nginx ingress-nginx/ingress-nginx
# Fails
`kubectl delete statefulset --all`
#
`helm uninstall dev-redis`
- http://localhost:8080/

#
`kubectl get service nginx-ingress-nginx-controller --namespace=default`