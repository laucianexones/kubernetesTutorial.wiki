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

## How to manage labels
```
$ kubectl get deployments.apps --show-labels  
NAME      READY   UP-TO-DATE   AVAILABLE   AGE     LABELS
demodep   1/1     1            1           5m42s   app=demodep
$
$
$ kubectl label demodep state=demo
error: the server doesn't have a resource type "demodep"
$ kubectl label deployment demodep state=demo
deployment.apps/demodep labeled
$ kubectl get deployments.apps --show-labels
NAME      READY   UP-TO-DATE   AVAILABLE   AGE     LABELS
demodep   1/1     1            1           7m55s   app=demodep,state=demo
```

how to select using labels
```
$ kubectl get deployments.apps --selector state=demo
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
demodep   1/1     1            1           10m
```

## Rolling upgrades

```
$ kubectl explain deployments.spec.strategy
KIND:     Deployment
VERSION:  apps/v1

RESOURCE: strategy <Object>

DESCRIPTION:
     The deployment strategy to use to replace existing pods with new ones.

     DeploymentStrategy describes how to replace existing pods with new ones.

FIELDS:
   rollingUpdate        <Object>
     Rolling update config params. Present only if DeploymentStrategyType =
     RollingUpdate.

   type <string>
     Type of deployment. Can be "Recreate" or "RollingUpdate". Default is
     RollingUpdate.
```


## Deployment history

example deployment file
```
$ cat newdeploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: demodep
  name: demodep
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2
      maxUnavailable: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx
        name: nginx
        resources: {}
status: {}
```

deployment
```
$ kubectl create -f newdeploy.yaml
deployment.apps/demodep created

$ kubectl get deployments.apps
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
demodep   5/5     5            5           78s
$ kubectl get pod
NAME                       READY   STATUS    RESTARTS   AGE
demodep-86c57db685-ndtqf   1/1     Running   0          84s
demodep-86c57db685-nxdpk   1/1     Running   0          84s
demodep-86c57db685-rrtcm   1/1     Running   0          84s
demodep-86c57db685-sb8zx   1/1     Running   0          84s
demodep-86c57db685-vs876   1/1     Running   0          84s


$ kubectl rollout history deployment
deployment.apps/demodep
REVISION  CHANGE-CAUSE
1         <none>
```

edit deployments command will automatically trigger the roll-out upgrade.
```
$ kubectl describe deployments.apps demodep | grep -i image
    Image:        nginx
$ kubectl edit deployments.apps demodep
deployment.apps/demodep edited
$ kubectl describe deployments.apps demodep | grep -i image
    Image:        nginx:1.15


$ kubectl rollout history deployment
deployment.apps/demodep
REVISION  CHANGE-CAUSE
1         <none>
2         <none>

$ kubectl get all
NAME                          READY   STATUS    RESTARTS   AGE
pod/demodep-d874fc796-26kk2   1/1     Running   0          92s
pod/demodep-d874fc796-cdwz5   1/1     Running   0          90s
pod/demodep-d874fc796-k5cxn   1/1     Running   0          100s
pod/demodep-d874fc796-lt5wx   1/1     Running   0          99s
pod/demodep-d874fc796-wl2r4   1/1     Running   0          100s

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   42m

NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/demodep   5/5     5            5           7m19s

NAME                                 DESIRED   CURRENT   READY   AGE
replicaset.apps/demodep-86c57db685   0         0         0       7m19s
replicaset.apps/demodep-d874fc796    5         5         5       100s
```

undo the rollout
```
$ kubectl rollout undo deployment demodep --to-revision=1
deployment.apps/demodep rolled back
$ kubectl get all
NAME                           READY   STATUS              RESTARTS   AGE
pod/demodep-86c57db685-9mb5g   1/1     Running             0          10s
pod/demodep-86c57db685-gkmq2   1/1     Running             0          10s
pod/demodep-86c57db685-jtfnp   0/1     ContainerCreating   0          6s
pod/demodep-86c57db685-tqjrv   0/1     ContainerCreating   0          4s
pod/demodep-86c57db685-w7l25   1/1     Running             0          10s
pod/demodep-d874fc796-26kk2    0/1     Terminating         0          5m26s
pod/demodep-d874fc796-k5cxn    0/1     Terminating         0          5m34s
pod/demodep-d874fc796-lt5wx    1/1     Running             0          5m33s
pod/demodep-d874fc796-wl2r4    0/1     Terminating         0          5m34s

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   46m

NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/demodep   4/5     5            4           11m

NAME                                 DESIRED   CURRENT   READY   AGE
replicaset.apps/demodep-86c57db685   5         5         3       11m
replicaset.apps/demodep-d874fc796    1         1         1       5m34s
```

- initContainer
- statefulSets
- deamonSets