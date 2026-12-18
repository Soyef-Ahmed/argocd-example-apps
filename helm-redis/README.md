# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/Soyef-Ahmed/argocd-example-apps
# cd into the cloned directory
git checkout 12dff0bc6f4e642cd56af25c5f66b144c12835ca
helm template development-helm-redis . --namespace development --include-crds
```
