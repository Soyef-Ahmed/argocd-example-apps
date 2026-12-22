# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/Soyef-Ahmed/argocd-example-apps
# cd into the cloned directory
git checkout b195bcdd5cafed0965dcaa21b5839727b08ce156
helm template development-helm-guestbook . --namespace development --include-crds
```
