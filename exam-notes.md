
```
export do="--dry-run=client -o yaml"
export now="--force --grace-period 0
```

```
kube-proxy iptables rules:
> iptables-save | grep <some service of interest>
```

```
Write the names of all namespaced Kubernetes resources
k api-resources --namespaced -o name
```

```
Resource use:
kubectl top node
kubectl top pod --container
```

```
Join a worker node to a cluster
kubeadm token create --print-join-command
```

```
Retrieve data from etcd
ETCD in Kubernetes stores data under /registry/{type}/{namespace}/{name}
```
