## CLO835 Assignment 2 - Kubernetes Manifests

### Apply order (high level)
1. Create namespaces (if not already): mysql, employees
2. Apply MySQL manifests
3. Apply Employees manifests
4. Verify services (NodePort 30000)

### Useful commands
- kubectl get pods -A
- kubectl -n employees get svc -o wide
- curl http://127.0.0.1:30000
