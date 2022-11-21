### kubeapps
https://kubeapps.dev/
#
Step 1: Install Kubeapps (for demo purposes)

```
  helm repo add bitnami https://charts.bitnami.com/bitnami
    

  helm install -n kubeapps --create-namespace kubeapps bitnami/kubeapps
```    
Step 2: Create a demo credential with which to access Kubeapps and Kubernetes

```
  kubectl create --namespace default serviceaccount kubeapps-operator
    

  kubectl create clusterrolebinding kubeapps-operator --clusterrole=cluster-admin --serviceaccount=default:kubeapps-operator
```    
```
  cat <<EOF | kubectl apply -f -
  apiVersion: v1
  kind: Secret
  metadata:
    name: kubeapps-operator-token
    namespace: default
    annotations:
      kubernetes.io/service-account.name: kubeapps-operator
  type: kubernetes.io/service-account-token
  EOF
```    
```
  kubectl get --namespace default secret kubeapps-operator-token -o go-template='{{.data.token | base64decode}}'
 ```       
Business card
Icon user inside a shield
Step 3: Start the Kubeapps Dashboard

```
  kubectl port-forward -n kubeapps svc/kubeapps 8080:80
```
### Ingress

Setup Ingress and point `my.kubeapps.internal` to your load balancer. I do this in video here: 
```
C:\Windows\System32\drivers\etc
ipconfig /flushdns
```