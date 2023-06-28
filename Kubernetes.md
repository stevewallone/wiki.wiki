# Deployment

## Rollout and Versioning

> k rollout status <deployment name>      <-- shows status
> k rollout history <deployment name>     <-- shows history of rollouts

## Strategy

- Recreate : Destroy all pods then recreate.
- Rolling Update (default) : roll through the pods bringing one down and then up in sequence.