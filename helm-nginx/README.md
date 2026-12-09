# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/Soyef-Ahmed/argocd-example-apps
# cd into the cloned directory
git checkout a7f1a8da874105fedd3881156f08f53f8515f1cc
helm template development-helm-nginx . --namespace development --include-crds
```
