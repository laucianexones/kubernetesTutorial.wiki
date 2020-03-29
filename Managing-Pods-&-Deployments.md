how to create a deployment YAML. 
```
$ kubectl create deployment --dry-run --image=nginx --output=yaml demodep > newdeploy.yaml
$ cat newdeploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: demodep
  name: demodep
spec:
  replicas: 1
  selector:
    matchLabels:
      app: demodep
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: demodep
    spec:
      containers:
      - image: nginx
        name: nginx
        resources: {}
status: {}


$ kubectl create -f newdeploy.yaml
deployment.apps/demodep created
$ kubectl get pods
NAME                       READY   STATUS    RESTARTS   AGE
demodep-668bbb6469-pvbvt   1/1     Running   0          19s
```

how to scale the deployment
```
$ kubectl scale deployment demodep --replicas=3
deployment.apps/demodep scaled

$ kubectl get all
NAME                           READY   STATUS    RESTARTS   AGE
pod/demodep-668bbb6469-b96xk   1/1     Running   0          6s
pod/demodep-668bbb6469-fqvdq   1/1     Running   0          6s
pod/demodep-668bbb6469-pvbvt   1/1     Running   0          2m30s

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   6m27s

NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/demodep   3/3     3            3           2m30s

NAME                                 DESIRED   CURRENT   READY   AGE
replicaset.apps/demodep-668bbb6469   3         3         3       2m30s
```

how to scale - v2
```
$ kubectl edit deployments.apps demodep
deployment.apps/demodep edited
```