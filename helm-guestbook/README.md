# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/Soyef-Ahmed/argocd-example-apps
# cd into the cloned directory
git checkout 123522f688a05e71b1f1a0e507a8b3f29317c0df
helm template . --name-template development-helm-guestbook --namespace development --include-crds
```
