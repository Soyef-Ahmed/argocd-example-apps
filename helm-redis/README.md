# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/Soyef-Ahmed/argocd-example-apps
# cd into the cloned directory
git checkout f90174bd97c4c5624a7390f5b12ad48bd5137ccc
helm template . --name-template development-helm-redis --namespace development --include-crds
```
