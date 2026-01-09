# Deploy
kubectl apply -f serviceaccount.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml

# Check what was created
kubectl get all,sa,ingress -l app=my-webapp

# Problems to highlight:
- Need to apply 4 separate files
- Hard to change replica count across environments
- Difficult to version and rollback
- Values are hardcoded (namespace, image version, replicas)

# Cleanup
kubectl delete -f .
cd ..
