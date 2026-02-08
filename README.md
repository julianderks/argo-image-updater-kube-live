# argo-image-updater-kube-live

Test repository for validating argocd-image-updater support for Argo CD `sourceHydrator`.

## Structure

- `values.yaml` — image name + tag that the image updater will update via git write-back
- `argocd/application.yaml` — Argo CD Application using `spec.sourceHydrator`
- `argocd/imageupdater.yaml` — ImageUpdater CR (new CRD style) that watches the Application

## Usage

1. Apply the Argo CD Application and ImageUpdater CR:

   ```bash
   kubectl apply -f argocd/application.yaml
   kubectl apply -f argocd/imageupdater.yaml
   ```

2. The image updater will detect newer `nginx` semver tags and commit the updated tag to `values.yaml` via git write-back.
