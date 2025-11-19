# Example Workloads

This directory contains example Kubernetes manifests to test YuniKorn scheduling with Karpenter autoscaling.

## Simple Examples

### Simple Nginx Pod
Basic pod to verify YuniKorn scheduling works:
```bash
kubectl apply -f simple-nginx.yaml
kubectl get pods -w
```

### Test Deployment
Small deployment that will trigger Karpenter to create nodes:
```bash
kubectl apply -f test-deployment.yaml
kubectl get nodes -w  # Watch nodes being created
```

## Autoscaling Demo

### Large Scale Test
Deploy multiple workloads to see Karpenter scale multiple nodes:
```bash
kubectl apply -f autoscaling-test.yaml

# Watch the autoscaling happen
kubectl get nodes -w
kubectl get pods -n autoscale-demo -w
```

### Monitor in YuniKorn UI
```bash
kubectl port-forward svc/yunikorn-service 9889:9889 -n yunikorn
# Open http://localhost:9889 in your browser
```

## YuniKorn Queue Configuration

### Apply Custom Queue Config
Configure YuniKorn with custom queues and resource limits:
```bash
kubectl apply -f yunikorn-queue-config.yaml

# Restart YuniKorn scheduler to pick up new config
kubectl rollout restart deployment/yunikorn-scheduler -n yunikorn
```

### Use Custom Queues
After applying the queue config, you can assign pods to specific queues using labels:
```yaml
metadata:
  labels:
    queue: "root.production"  # or root.development, root.default
```

## Cleanup

```bash
# Delete specific namespace
kubectl delete namespace test-autoscaling
kubectl delete namespace autoscale-demo

# Or delete individual resources
kubectl delete -f simple-nginx.yaml
kubectl delete -f test-deployment.yaml
kubectl delete -f autoscaling-test.yaml
```

## Notes

- All workloads use `schedulerName: yunikorn` to ensure YuniKorn schedules them
- Workloads include toleration for `kwok.x-k8s.io/node` so they can be scheduled on KWOK fake nodes
- Resource requests trigger Karpenter to provision new nodes when needed
- YuniKorn tracks applications using the `applicationId` label
