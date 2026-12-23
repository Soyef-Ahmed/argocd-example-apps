# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/Soyef-Ahmed/argocd-example-apps
# cd into the cloned directory
git checkout 75e7da49f3ca627e11ce68f882291e9798258962
helm template staging-helm-redis . --namespace staging --include-crds
```
