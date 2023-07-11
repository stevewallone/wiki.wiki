# Commands
**Autocompletion**
```
source <(kubectl completion bash) # set up autocomplete in bash into the current shell, bash-completion package should be installed first.
echo "source <(kubectl completion bash)" >> ~/.bashrc # add autocomplete permanently to your bash shell.
alias k=kubectl
complete -o default -F __start_kubectl k
```

# Pod
```
spec:
  containers:
    - name: mypod
      env:
        - name: SOMENAME
          value: somevalue
        - name: SOMENAME_CONFIG_MAP
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_COLOR
        - name: SOMENAME_SECRET
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: DB_PASSWORD
      envFrom:
        - configMapRef:
            name: app-config
      envFrom:
        - secretRef
            name: app-config
      command: ["sleep2.0"]            <-- overrides the ENTRYPOINT in the docker file
      args: ["10"]                     <-- overrides the CMD in the docker file
  volumes:
    - name: app-config-volume
      configMap:
        name: app-config
    - name: app-secret-volume          <-- creates a directory /opt/app-secret-volumes with each attribute as a file.
      secret:
        secretName: app-secret
```

## Security Context
```
apiVersion: v1
kind: Pod
metadata:
  name: security-context-demo-4
spec:
  containers:
  - name: sec-ctx-4
    image: gcr.io/google-samples/node-hello:1.0
    securityContext:
      capabilities:
        add: ["NET_ADMIN", "SYS_TIME"]
```

# Service
To create a service that exposes a pod use the `expose` command.
```
k expose pod messaging --port 6379 --name messaging-service
k expose deploy my-deploy --name=my-deploy-service --type NodePort --port 8080
```


# Deployment

k apply -f deployment-definition.yml<br>
k set image deployment/my-deployment nginx-container=nginx:1.9.1<br>

k rollout undo <deployment name>        <-- rollback a deployment.

## Rollout and Versioning
```
> k rollout status <deployment name>      <-- shows status
> k rollout history <deployment name>     <-- shows history of rollouts
```
## Strategy

- Recreate : Destroy all pods then recreate. Scale current replica set to 0. Create new one at replica count.
- Rolling Update (default) : roll through the pods bringing one down and then up in sequence. Scale current replica set incrementally down by one. Scale new replica set up incrementally by one.

# Network Policy
Note: Network policies must be support by the networking solution. i.e. calico, weave-net. flannel does not support network policies. A network policy is linked to a pod using the "podSelector" field.

```
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: test-network-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db                      <-- Bind policy to pods with this label
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
               name: api-pod         <-- only allow traffic from pods with this label
          namespaceSelector:
            matchLabels:
              name: prod             <-- limits to pods in namespaces with the label "name: prod"
      ports:                         <-- only allow traffic over these ports.
        - protocol: TCP
          port: 80
```

# Secret

# kube-proxy
To see iptable rules use the `iptables-save` command.
