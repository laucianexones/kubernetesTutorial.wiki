# ClusterIP  

Cluster IP is the default approach when creating a Kubernetes Service. The service is **allocated an internal IP that other components can use to access the pods** . By having a single IP address it enables the service to be load balanced across multiple Pods.  

```yaml
master $ cat clusterip.yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp1-clusterip-svc
  labels:
    app: webapp1-clusterip
spec:
  ports:
  - port: 80
  selector:
    app: webapp1-clusterip
---
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: webapp1-clusterip-deployment
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: webapp1-clusterip
    spec:
      containers:
      - name: webapp1-clusterip-pod
        image: katacoda/docker-http-server:latest
        ports:
        - containerPort: 80
---
```

```
master $ kubectl apply -f clusterip.yaml
service/webapp1-clusterip-svc created
deployment.extensions/webapp1-clusterip-deployment created

master $ kubectl get pods
NAME                                            READY   STATUS    RESTARTS   AGE
webapp1-clusterip-deployment-669c7c65c4-lzmhz   1/1     Running   0          45s
webapp1-clusterip-deployment-669c7c65c4-mj8zv   1/1     Running   0          45s
master $ kubectl get svc
NAME                    TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)   AGE
kubernetes              ClusterIP   10.96.0.1     <none>        443/TCP   5m58s
webapp1-clusterip-svc   ClusterIP   10.97.89.29   <none>        80/TCP    51s
```

After deploying, the service can be accessed via the ClusterIP allocated.
```
master $ export CLUSTER_IP=$(kubectl get services/webapp1-clusterip-svc -o go-template='{{(index .spec.clusterIP)}}')
master $ echo CLUSTER_IP=$CLUSTER_IPCLUSTER_IP=10.97.89.29
master $ curl $CLUSTER_IP:80
<h1>This request was processed by host: webapp1-clusterip-deployment-669c7c65c4-lzmhz</h1>
```

Multiple requests will showcase how the service load balancers across multiple Pods based on the common label selector

```
master $ for i in {1..10}; do curl $CLUSTER_IP:80; done
<h1>This request was processed by host: webapp1-clusterip-deployment-669c7c65c4-mj8zv</h1>
<h1>This request was processed by host: webapp1-clusterip-deployment-669c7c65c4-lzmhz</h1>
<h1>This request was processed by host: webapp1-clusterip-deployment-669c7c65c4-lzmhz</h1>
<h1>This request was processed by host: webapp1-clusterip-deployment-669c7c65c4-lzmhz</h1>
<h1>This request was processed by host: webapp1-clusterip-deployment-669c7c65c4-lzmhz</h1>
<h1>This request was processed by host: webapp1-clusterip-deployment-669c7c65c4-lzmhz</h1>
<h1>This request was processed by host: webapp1-clusterip-deployment-669c7c65c4-lzmhz</h1>
<h1>This request was processed by host: webapp1-clusterip-deployment-669c7c65c4-lzmhz</h1>
<h1>This request was processed by host: webapp1-clusterip-deployment-669c7c65c4-mj8zv</h1>
<h1>This request was processed by host: webapp1-clusterip-deployment-669c7c65c4-mj8zv</h1>
```

# Target Port
Target ports allows us to separate the port the service is available on from the port the application is listening on. TargetPort is the Port which the application is configured to listen on. Port is how the application will be accessed from the outside.  

```yaml
master $ cat clusterip-target.yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp1-clusterip-targetport-svc
  labels:
    app: webapp1-clusterip-targetport
spec:
  ports:
  - port: 8080
    targetPort: 80
  selector:
    app: webapp1-clusterip-targetport
---
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: webapp1-clusterip-targetport-deployment
spec:  replicas: 2
  template:
    metadata:
      labels:
        app: webapp1-clusterip-targetport
    spec:
      containers:
      - name: webapp1-clusterip-targetport-pod
        image: katacoda/docker-http-server:latest
        ports:
        - containerPort: 80
---
```

Apply the yaml and verify the resources
```
master $ kubectl apply -f clusterip-target.yaml
service/webapp1-clusterip-targetport-svc created
deployment.extensions/webapp1-clusterip-targetport-deployment created
master $ kubectl get svc
NAME                               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
kubernetes                         ClusterIP   10.96.0.1       <none>        443/TCP    19m
webapp1-clusterip-svc              ClusterIP   10.97.89.29     <none>        80/TCP     14m
webapp1-clusterip-targetport-svc   ClusterIP   10.107.83.161   <none>        8080/TCP   9s
master $ kubectl describe svc/webapp1-clusterip-targetport-svc
Name:              webapp1-clusterip-targetport-svc
Namespace:         default
Labels:            app=webapp1-clusterip-targetport
Annotations:       kubectl.kubernetes.io/last-applied-configuration:
                     {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"labels":{"app":"webapp1-clusterip-targetport"},"name":"webapp1-clusterip...
Selector:          app=webapp1-clusterip-targetport
Type:              ClusterIP
IP:                10.107.83.161
Port:              <unset>  8080/TCP
TargetPort:        80/TCP
Endpoints:         10.32.0.6:80,10.32.0.7:80
Session Affinity:  None
Events:            <none>
```

After the service and pods have deployed, it can be accessed via the cluster IP as before, but this time on the defined port 8080. The application itself is still configured to listen on port 80. Kubernetes Service manages the translation between the two.
```
master $ export CLUSTER_IP=$(kubectl get services/webapp1-clusterip-targetport-svc -o go-template='{{(index .spec.clusterIP)}}')
master $ echo CLUSTER_IP=$CLUSTER_IP
CLUSTER_IP=10.107.83.161
master $ curl $CLUSTER_IP:8080
<h1>This request was processed by host: webapp1-clusterip-targetport-deployment-5599945ff4-p5865</h1>
master $ curl $CLUSTER_IP:8080
```

# NodePort

While TargetPort and ClusterIP make it available to inside the cluster, the NodePort exposes the service on **each Node’s IP via the defined static port**.  
No matter which Node within the cluster is accessed, the service will be reachable based on the port number defined.

```yaml
master $ cat nodeport.yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp1-nodeport-svc
  labels:
    app: webapp1-nodeport
spec:
  type: NodePort
  ports:
  - port: 80
    nodePort: 30080
  selector:
    app: webapp1-nodeport
---
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: webapp1-nodeport-deployment
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: webapp1-nodeport
    spec:      containers:
      - name: webapp1-nodeport-pod
        image: katacoda/docker-http-server:latest
        ports:
        - containerPort: 80
---
```

The service can now be reached via the Node's IP address on the NodePort defined.
```
master $ kubectl apply -f nodeport.yaml
service/webapp1-nodeport-svc created
deployment.extensions/webapp1-nodeport-deployment created
master $ kubectl get svc
NAME                               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes                         ClusterIP   10.96.0.1       <none>        443/TCP        31m
webapp1-clusterip-svc              ClusterIP   10.97.89.29     <none>        80/TCP         25m
webapp1-clusterip-targetport-svc   ClusterIP   10.107.83.161   <none>        8080/TCP       11m
webapp1-nodeport-svc               NodePort    10.99.54.212    <none>        80:30080/TCP   3s

master $ kubectl describe nodes master | grep 172
#  InternalIP:  172.17.0.27

master $ curl 172.17.0.27:30080
<h1>This request was processed by host: webapp1-nodeport-deployment-677bd89b96-9t6nv</h1>
```

# External IPs

Another approach to making a service available outside of the cluster is via External IP addresses.

```yaml
master $ cat externalip.yaml
apiVersion: v1kind: Service
metadata:  name: webapp1-externalip-svc
  labels:    app: webapp1-externalip
spec:  ports:
  - port: 80  externalIPs:
  - 172.17.0.27  selector:
    app: webapp1-externalip
---
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: webapp1-externalip-deployment
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: webapp1-externalip
    spec:
      containers:
      - name: webapp1-externalip-pod
        image: katacoda/docker-http-server:latest
        ports:
        - containerPort: 80
---
```

The service is now bound to the IP address and Port 80 of the master node.
```
master $ kubectl apply -f externalip.yaml
service/webapp1-externalip-svc createddeployment.extensions/webapp1-externalip-deployment created
master $ kubectl get svcNAME                               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes                         ClusterIP   10.96.0.1       <none>        443/TCP        37mwebapp1-clusterip-svc              ClusterIP   10.97.89.29     <none>        80/TCP         32m
webapp1-clusterip-targetport-svc   ClusterIP   10.107.83.161   <none>        8080/TCP       17mwebapp1-externalip-svc             ClusterIP   10.108.117.58   172.17.0.27   80/TCP         5s
webapp1-nodeport-svc               NodePort    10.99.54.212    <none>        80:30080/TCP   6m12smaster $ curl 172.17.0.27
<h1>This request was processed by host: webapp1-externalip-deployment-6446b488f8-qnrpm</h1>
```

# Load Balancer
When running in the cloud, such as EC2 or Azure, it's possible to configure and assign a Public IP address issued via the cloud provider. This will be issued via a Load Balancer such as ELB. This allows additional public IP addresses to be allocated to a Kubernetes cluster without interacting directly with the cloud provider.  

```yaml
master $ cat cloudprovider.yaml #
apiVersion: extensions/v1beta1
kind: DaemonSet
metadata:
  name: kube-keepalived-vip
  namespace: kube-system
spec:
  template:
    metadata:
      labels:
        name: kube-keepalived-vip
    spec:
      hostNetwork: true
      containers:
        - image: gcr.io/google_containers/kube-keepalived-vip:0.9
          name: kube-keepalived-vip
          imagePullPolicy: Always
          securityContext:
            privileged: true
          volumeMounts:
            - mountPath: /lib/modules
              name: modules
              readOnly: true
            - mountPath: /dev
              name: dev
          # use downward API
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
          # to use unicast
          args:
          - --services-configmap=kube-system/vip-configmap
          # unicast uses the ip of the nodes instead of multicast
          # this is useful if running in cloud providers (like AWS)
          #- --use-unicast=true
      volumes:
        - name: modules
          hostPath:
            path: /lib/modules
        - name: dev
          hostPath:
            path: /dev
      nodeSelector:
        # type: worker # adjust this to match your worker nodes
---
## We also create an empty ConfigMap to hold our config
apiVersion: v1
kind: ConfigMap
metadata:
  name: vip-configmap
  namespace: kube-system
data:
---
apiVersion: apps/v1beta1
kind: Deployment
metadata:
  labels:
    app: keepalived-cloud-provider
  name: keepalived-cloud-provider
  namespace: kube-system
spec:
  replicas: 1
  revisionHistoryLimit: 2
  selector:
    matchLabels:
      app: keepalived-cloud-provider
  strategy:
    type: RollingUpdate
  template:
    metadata:
      annotations:
        scheduler.alpha.kubernetes.io/critical-pod: ""
        scheduler.alpha.kubernetes.io/tolerations: '[{"key":"CriticalAddonsOnly", "operator":"Exists"}]'
      labels:
        app: keepalived-cloud-provider
    spec:
      containers:
      - name: keepalived-cloud-provider
        image: quay.io/munnerz/keepalived-cloud-provider:0.0.1
        imagePullPolicy: IfNotPresent
        env:
        - name: KEEPALIVED_NAMESPACE
          value: kube-system
        - name: KEEPALIVED_CONFIG_MAP
          value: vip-configmap
        - name: KEEPALIVED_SERVICE_CIDR
          value: 10.10.0.0/26 # pick a CIDR that is explicitly reserved for keepalived
        volumeMounts:
        - name: certs
          mountPath: /etc/ssl/certs
        resources:
          requests:
            cpu: 200m
        livenessProbe:
          httpGet:
            path: /healthz
            port: 10252
            host: 127.0.0.1
          initialDelaySeconds: 15
          timeoutSeconds: 15
          failureThreshold: 8
      volumes:
      - name: certs
        hostPath:
          path: /etc/ssl/certs
```

```
master $ kubectl apply -f loadbalancer.yaml
service/webapp1-loadbalancer-svc created
deployment.extensions/webapp1-loadbalancer-deployment created
master $ kubectl get svc
NAME                               TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes                         ClusterIP      10.96.0.1       <none>        443/TCP        43m
webapp1-clusterip-svc              ClusterIP      10.97.89.29     <none>        80/TCP         38m
webapp1-clusterip-targetport-svc   ClusterIP      10.107.83.161   <none>        8080/TCP       23m
webapp1-externalip-svc             ClusterIP      10.108.117.58   172.17.0.27   80/TCP         6m7s
webapp1-loadbalancer-svc           LoadBalancer   10.101.140.77   10.10.0.1     80:31597/TCP   4s
webapp1-nodeport-svc               NodePort       10.99.54.212    <none>        80:30080/TCP   12m

master $ export LoadBalancerIP=$(kubectl get services/webapp1-loadbalancer-svc -o go-template='{{(index .status.loadBalancer.ingress 0).ip}
}')
master $ echo LoadBalancerIP=$LoadBalancerIP
LoadBalancerIP=10.10.0.1
master $ curl $LoadBalancerIP
<h1>This request was processed by host: webapp1-loadbalancer-deployment-f45b8d9cd-nnnbw</h1>

```


