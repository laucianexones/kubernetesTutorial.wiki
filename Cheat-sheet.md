## Namespaces
```
kubectl get ns

kubectl get all --all-namespaces

kubectl create ns dev

kubectl describe ns dev

kubectl get ns dev -o yaml
```

## Pods and deployments
```
kubectl create deployment --dry-run --image=nginx --output=yaml demodep > demodep.yaml
kubectl scale deployment demodep --replicas=3
```

how to edit the deployment on the command line
```
kubectl -n test edit deployment demodep
```