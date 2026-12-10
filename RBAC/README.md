# RBAC

Preferrably you do NOT try this in a kubie session, as it will not persist your
changes in the `~/.kube/config` file.

## Create the serviceAccount and prepare the KUBECONFIG

```bash
kubectl config current-context
kubectl create serviceaccount demo-user
TOKEN=$(kubectl create token demo-user)
kubectl config set-credentials demo-user --token=$TOKEN
kubectl config set-context demo-user-context --cluster="api-dmz-kurs-ars-computer-de:6443" --user=demo-user --namespace=schulungXXwork # adjust to your namespace
kubectl config current-context
kubectl config use-context demo-user-context
# check the kubeconfig file
cat ~/.kube/config # use 'cat $KUBECONFIG' in a kubie session)
kubectl get pods
```

At this point the serviceAccount is used to talk to the cluster, but is
forbidden from listing pods.

## Create a role and rolebinding for the serviceAccount

Please adapt the namespace name in the `rolebinding-demo.yml` file.

```bash
kubectl config use-context dmz
kubectl apply -f role-demo.yml
kubectl apply -f rolebinding-demo.yml
kubectl config use-context demo-user-context
kubectl get pods
```

## Create a new pod

```bash
kubectl run nginx --image=quay.io/packit/nginx-unprivileged
kubectl get pods
kubectl delete pod nginx
```

What happened on the last command?
