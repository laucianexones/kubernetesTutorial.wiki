## kubectl management
```
set -x KUBECONFIG $HOME/.kube/config

set -g theme_display_k8s_context yes
set -g theme_display_k8s_namespace yes
```
more to be found at https://github.com/oh-my-fish/theme-bobthefish



## Namespaces
```
kubectl get ns

kubectl get all --all-namespaces

kubectl create ns dev

kubectl describe ns dev

kubectl get ns dev -o yaml
```

change the namespace for all subsequent requests by modifying the current context
```
kubectl config set-context $(kubectl config current-context) --namespace kube-public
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

describe the pod
```
kubectl describe pod demodep-694b97664c-mzck4
```