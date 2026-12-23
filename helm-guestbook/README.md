# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/Soyef-Ahmed/argocd-example-apps
# cd into the cloned directory
git checkout 905622436280e85daa7c8a4eed8640eda03b852a
helm template development-helm-guestbook . --namespace development --include-crds
```
