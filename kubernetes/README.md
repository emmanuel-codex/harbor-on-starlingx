## Use Harbor Registry in Kubernetes deployments

Assumes Harbor registry DNS name as core.harbor.domain. Modify as needed. 

Create secret for Harbor Registry 
```
kubectl create secret docker-registry harbor-pull-secret \
  --docker-server=core.harbor.domain:30003 \
  --docker-username=admin \
  --docker-password=Harbor12345 \
  -n harbor
```

Create the pod using the provided pod manifest
```
kubectl apply -f pod.yml
```
Check that pod is running and image pulled successfully
```
kubectl get pods -n harbor
kubectl describe pods harbor-test-pod -n harbor
```
