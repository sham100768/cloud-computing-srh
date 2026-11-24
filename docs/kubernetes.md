# Kubernetes on GKE — Session 4

## Deployment

Deployed the shipment event generator to Google Kubernetes Engine (GKE) using a Kubernetes Deployment.

- **Cluster:** `freight`
- **Region:** `europe-west3`
- **Artifact Registry:** `europe-west3-docker.pkg.dev/cc-sonal/freight`
- **Image:** `generator:v1`
- **Replicas:** 1

## Pod Inspection

Used `kubectl get pods` and `kubectl logs` to verify that the generator was running and continuously producing shipment events in JSON format.

## Self-Healing

Deleted the running pod using:

```bash
kubectl delete pod -l app=generator
```

Kubernetes automatically created a replacement pod because the Deployment maintains the desired replica count. The replacement pod reached the Running state without manual intervention.

## Scaling

Scaled the Deployment from one replica to three:

```bash
kubectl scale deployment generator --replicas=3
kubectl get pods -o wide
```

Verified that all three pods were running and independently generating shipment events. Scaled back to one replica afterward.

## Configuration Update

Updated the generator configuration:

- `MODE=air`
- `RATE=5`

Applied the changes using `kubectl apply` and verified the rollout and generated events.

## Rollout History and Rollback

Inspected Deployment revisions:

```bash
kubectl rollout history deployment/generator
kubectl rollout history deployment/generator --revision=2
kubectl rollout history deployment/generator --revision=3
```

Revision 2 contained an invalid rate value (`S`), which caused the application to crash. Corrected the configuration to `RATE=5`, then practised rolling back and restoring the working revision.

Final verification:

```bash
kubectl rollout status deployment/generator
kubectl get pods
```

The final Deployment was healthy with one running replica, `MODE=air`, and `RATE=5`.
