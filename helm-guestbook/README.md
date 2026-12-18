# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/Soyef-Ahmed/argocd-example-apps
# cd into the cloned directory
git checkout 7e136f77e50cbb130040f20b42dd1d5ac7540b5b
helm template development-helm-guestbook . --namespace development --include-crds
```
