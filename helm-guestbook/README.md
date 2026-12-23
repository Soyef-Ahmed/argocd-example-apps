# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/Soyef-Ahmed/argocd-example-apps
# cd into the cloned directory
git checkout 48866ec00807f4671574c045ed74426840a913a2
helm template staging-helm-guestbook . --namespace staging --include-crds
```
