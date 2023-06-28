# Deployment

k apply -f deployment-definition.yml<br>
k set image deployment/my-deployment nginx-container=nginx:1.9.1<br>

## Rollout and Versioning
```
> k rollout status <deployment name>      <-- shows status
> k rollout history <deployment name>     <-- shows history of rollouts
```
## Strategy

- Recreate : Destroy all pods then recreate. Scale current replica set to 0. Create new one at replica count.
- Rolling Update (default) : roll through the pods bringing one down and then up in sequence. Scale current replica set incrementally down by one. Scale new replica set up incrementally by one.