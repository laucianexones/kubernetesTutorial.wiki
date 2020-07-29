- Kubernetes allows you to create secrets that are mounted to a pod via environment variables or as a volume.
- This allows secrets, such as SSL certificates or passwords, to only be managed via an infrastructure team in a secure way instead of having the passwords stored within the application's deployment artefacts.

# Create Secrets
Kubernetes requires secrets to be encoded as Base64 strings.
```
master $ username=$(echo -n "admin" | base64)
master $ password=$(echo -n "a62fjbd37942dcs" | base64)
```

The secret is defined using yaml. We will use the variables defined above and provide them with friendly labels which our application can use. This will create a collection of key/value secrets that can be accessed via the name, in this case _test-secret_

```yaml
master $ cat secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: test-secret
type: Opaque
data:
  username: YWRtaW4=
  password: YTYyZmpiZDM3OTQyZGNz
```

This yaml file can be used to with Kubectl to create our secret. When launching pods that require access to the secret we'll refer to the collection via the friendly-name.

```
master $ kubectl create -f secret.yaml
secret/test-secret created
master $ kubectl get secrets
NAME                  TYPE                                  DATA   AGE
default-token-z9572   kubernetes.io/service-account-token   3      13m
test-secret           Opaque                                2      1s
```

# keeping binary files as secret

first create a secret with the binary
```
master $ kubectl create secret generic keytab-secret2 --from-file=./secretfile  --from-literal=username=devuser
secret/keytab-secret2 created
master $ kubectl get secrets keytab-secret2 --output=yaml > keytab.secret.yaml
```

now create a pod with the secret, mounted as volume
```
master $ cat secret-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-vol-pod
spec:
  volumes:
  - name: secret-volume
    secret:
      secretName: keytab-secret2
  containers:
    - name: test-container
      image: alpine:latest
      command: ["sleep", "9999"]
      volumeMounts:
          - name: secret-volume
            mountPath: /etc/secret-volume
```

a pod will be created with the secrets, mounted as a separate volume
```
master $ kubectl apply -f secret-pod.yaml
pod/secret-vol-pod created
master $ kubectl exec -it secret-vol-pod cat /etc/secret-volume/secretfilevery secret text
master $ kubectl exec -it secret-vol-pod cat /etc/secret-volume/username
devusermaster $
```

# Consume via Environment Variables
With the file secret-env.yaml we've defined a Pod which has environment variables populated from the previously created secret.

To populate the environment variable we define the name, in this case SECRET_USERNAME, along with the name of the secrets collection and the key which containers the data.

```yaml
master $ cat secret-env.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-env-pod
spec:
  containers:
    - name: mycontainer
      image: alpine:latest
      command: ["sleep", "9999"]
      env:
        - name: SECRET_USERNAME
          valueFrom:
            secretKeyRef:
              name: test-secret
              key: username
        - name: SECRET_PASSWORD
          valueFrom:
            secretKeyRef:
              name: test-secret
              key: password
  restartPolicy: Never
```

## check for the results
Kubernetes decodes the base64 value when populating the environment variables. You should see the original username/password combination we defined. These variables can now be used for accessing APIs, Databases etc.
```
master $ kubectl create -f secret-env.yaml
pod/secret-env-pod created
master $ kubectl exec -it secret-env-pod env | grep SECRET_
SECRET_USERNAME=admin
SECRET_PASSWORD=a62fjbd37942dcs
```

# Consume via Volumes
The use of environment variables for storing secrets in memory can result in them accidentally leaking. The recommended approach is to use mount them as a Volume.  
When we define the container we mount our created volume to a particular directory. Applications will read the secrets as files from this path

```yaml
master $ cat secret-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-vol-pod
spec:
  volumes:
  - name: secret-volume
    secret:
      secretName: test-secret
  containers:
    - name: test-container
      image: alpine:latest
      command: ["sleep", "9999"]
      volumeMounts:
          - name: secret-volume
            mountPath: /etc/secret-volume
```

testing the volume secrets
```
master $ kubectl create -f secret-pod.yaml
pod/secret-vol-pod created
master $ kubectl exec -it secret-vol-pod ls /etc/secret-volume
password  username
master $ kubectl exec -it secret-vol-pod cat /etc/secret-volume/username
adminmaster $ kubectl exec -it secret-vol-pod cat /etc/secret-volume/password
a62fjbd37942dcsmaster $
```