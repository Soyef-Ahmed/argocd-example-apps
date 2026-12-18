# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/Soyef-Ahmed/argocd-example-apps
# cd into the cloned directory
git checkout 5161939674c3808434942ff58a931b5a7100f7d0
helm template development-helm-nginx . --namespace development --include-crds
```
