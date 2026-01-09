# Create the chart structure
helm create my-webapp

# Look at what was generated
tree my-webapp

# Validate the chart syntax
helm lint my-webapp

# See what would be deployed (dry-run)
helm template my-webapp ./my-webapp

# Install the chart
helm install my-webapp ./my-webapp

# Check what was created
kubectl get all,sa,ingress

# List Helm releases
helm list

# Get details about the release
helm status my-webapp

# See what values were used
helm get values my-webapp

# Deploy to "production" with different settings
helm template my-webapp ./my-webapp \
  --set replicaCount=3 \
  --set image.tag=1.26

# Compare the two deployments
kubectl get deployments
helm list

# Deploy with custom values
helm install webapp-prod2 ./my-webapp -f prod-values.yaml

# Upgrade the dev deployment
helm upgrade webapp-dev ./my-webapp --set replicaCount=4

# Check revision history
helm history webapp-dev

# Rollback to previous version
helm rollback webapp-dev 1

# Verify rollback
kubectl get deployment webapp-dev
helm history webapp-dev

# Uninstall releases
helm uninstall webapp-dev
helm uninstall webapp-prod
helm uninstall webapp-prod2

# Verify cleanup
kubectl get all
helm list

---
# When to use Helm:
- Deploying applications across multiple environments
- Managing application lifecycle (install, upgrade, rollback)
- Sharing applications within teams
- Working with complex, multi-resource applications