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
# Database
Go to RDS and click the Create Database button. Most options can be left at their default values. Amazon Aurora MySQL-Compatible Edition
#
The Master Username can be left as admin; enter a Master `Password` and then enter it again in Confirm Password.
#
Under DB instance class, pick an option that best meets your pricing needs. `db.r5.large`
#
Under Availability and Durability, -> Aurora Replica in another AZ.
#
Under Connectivity, make sure that it's in the VPC that was made as part of the EKS cluster.
#
Make RDS public If you want to be able to access it externally, you should set Public Access to 'Yes'.
#
Under VPC security group, select the ones titled eksctl-<EKS_cluster_name>-cluster-ClusterSharedNodeSecurityGroup-<random_string> and eks-clustersg-<EKS_cluster_name>-<random_string>.
#
Open the top-level Additional Configuration dropdown (not the one within Connectivity). Under Database Options-> Initial Database Name, name the default database and save this for later use in the Helm config file. Named: `xrenginedb`
#
Finally, click the Create Database button at the very bottom of the page.
#
Make RDS Public You will need to add a Security Group to the RDS instance that allows traffic over port 3306 (or whatever port you chose to run it on). You can have this SG only let in traffic from your IP address(es) if you want to be very secure about this, or from anywhere (0.0.0.0/0) if you're less concerned about someone getting access.
#
Grab `writer` instance hostname
#
On the AWS web client, go to EC2 -> Security Groups. There should be three SGs that have the node's name somewhere in their name; look for the one that is in the form eks-cluster-sg-<cluster_name>-<random_numbers>. It should NOT end with /ControlPlaneSecurityGroup or /ClusterSharedNodeSecurityGroup. Click on that, then the Inbound Rules tab, then click Edit Inbound Rules.
#
You'll need to add two rule sets:
#
-    `Type: Custom UDP; Port Range: 7000-8000; Source: Anywhere (or 'Custom 0.0.0.0/0')`
-    `Type: Custom TCP; Port Range: 7000-8000; Source: Anywhere (or 'Custom 0.0.0.0/0')`
- 3306? https://general-webapp.workshop.aws/lab1/step4.html
# Fails
`kubectl delete statefulset --all`
#
`helm uninstall dev-redis`
- http://localhost:8080/

#
`kubectl get service nginx-ingress-nginx-controller --namespace=default`