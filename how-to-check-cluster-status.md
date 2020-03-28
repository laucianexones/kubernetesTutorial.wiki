```
master $ kubectl version --short
Client Version: v1.14.0
Server Version: v1.14.0

master $ kubectl get componentstatuses
NAME                 STATUS    MESSAGE             ERROR
controller-manager   Healthy   ok
scheduler            Healthy   ok
etcd-0               Healthy   {"health":"true"}


master $ kubectl get nodes
NAME     STATUS   ROLES    AGE     VERSION
master   Ready    master   9m13s   v1.14.0
node01   Ready    <none>   9m      v1.14.0


master $ kubectl cluster-info
Kubernetes master is running at https://172.17.0.41:6443
dash-kubernetes-dashboard is running at https://172.17.0.41:6443/api/v1/namespaces/kube-system/services/dash-kubernetes-dashboard:http/proxy
KubeDNS is running at https://172.17.0.41:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

Checking for Helm & version
```
master $ helm version --short
v3.1.2+gd878d4d
```

Create & check a Pod
```
master $ kubectl run nginx-one --image=nginx --generator=run-pod/v1 --port=80
pod/nginx-one createdmaster 

$ kubectl get pods
NAME        READY   STATUS              RESTARTS   AGE
nginx-one   0/1     ContainerCreating   0          4s
```

expose the pod with a service
```
master $ kubectl expose pod nginx-one --type=NodePort
service/nginx-one exposed

master $ kubectl get servicesNAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.96.0.1      <none>        443/TCP        19mnginx-one    NodePort    10.97.99.253   <none>        80:31954/TCP   48s
```
The service is assigned a random Kubernetes NodePort (some value above 30000) and this next line will force the NodePort to 31111


```
master $ kubectl patch service nginx-one --type='json' --patch='[{"op": "replace", "path": "/spec/ports/0/nodePort", "value":31111}]'
service/nginx-one patched
```


***

## **Example 2**

```
$ kubectl create deployment first-deployment --image=katacoda/docker-http-server
deployment.apps/first-deployment created

$ kubectl get pods
NAME                               READY   STATUS    RESTARTS   AGE
first-deployment-666c48b44-xb957   1/1     Running   0          7s

$ kubectl expose deployment first-deployment --port=80 --type=NodePort
service/first-deployment exposed

$ export PORT=$(kubectl get svc first-deployment -o go-template='{{range.spec.ports}}{{if .nodePort}}{{.nodePort}{{"\n"}}{{end}}{{end}}')

$ echo "Accessing host01:$PORT"
Accessing host01:31137

$ curl host01:$PORT
<h1>This request was processed by host: first-deployment-666c48b44-xb957</h1>
$
```




