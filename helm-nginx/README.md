# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/Soyef-Ahmed/argocd-example-apps
# cd into the cloned directory
git checkout 98331a1f172cc87f09abf2a9fdbf88e2c7dfcc21
helm template development-helm-nginx . --namespace development --include-crds
```
