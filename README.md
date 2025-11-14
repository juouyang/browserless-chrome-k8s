# browserless-chrome-k8s


```
kubectl -n browserless create secret generic browserless-secret \
  --from-literal=TOKEN="請填入你的token" \
  --dry-run=client -o yaml > browserless-secret.yaml
```

```
kubeseal \
  --format=yaml \
  < browserless-secret.yaml \
  > browserless-sealedsecret.yaml
```