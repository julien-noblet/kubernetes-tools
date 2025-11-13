# Kubernetes monitoring (ArgoCD + Helm)

Ce dépôt contient des manifests ArgoCD pour déployer un ensemble d'outils de monitoring (Prometheus, Grafana, ...)
via Helm. Les PersistentVolumeClaims (PVC) utilisent la `StorageClass` Longhorn (déjà déployée dans le cluster).

Structure:

- `apps/argocd/` : manifests ArgoCD (app-of-apps + Applications Helm + namespace)

Usage rapide

1. Vérifier que ArgoCD est installé et accessible dans le namespace `argocd`.
2. Ce dépôt est privé : ArgoCD doit avoir accès via SSH. L'`Application` racine utilise une URL SSH git (`ssh://git@github.com/julien-noblet/kubernetes-tools.git`).

Accès au dépôt privé (SSH)

Option A — avec l'outil `argocd` (recommandé si vous avez l'outil et accès au server ArgoCD) :

```bash
# ajoutez le repo privé en SSH (remplacez le chemin vers votre clef privée)
argocd repo add git@github.com:julien-noblet/kubernetes-tools.git \
	--ssh-private-key-path ~/.ssh/id_rsa
```

Option B — créer un Secret Kubernetes pour ArgoCD (manuellement) :

```bash
# créez un secret contenant la clef privée
kubectl -n argocd create secret generic my-git-ssh \
	--from-file=sshPrivateKey=/path/to/id_rsa
# marquez-le comme repository pour ArgoCD
kubectl -n argocd annotate secret my-git-ssh "argocd.argoproj.io/secret-type=repository"
# puis éditez/patch si nécessaire pour ajouter l'URL ou d'autres métadonnées
```

3. Appliquer l'Application racine (créera les Applications enfants) :

```bash
# appliquer le 'root' app dans argocd (nécessite accès cluster + namespace argocd)
kubectl apply -f apps/argocd/00-monitoring-root.yaml -n argocd
```

Notes importantes
- Les Applications ArgoCD référencent des charts Helm distants (prometheus-community, grafana).
- Les valeurs essentielles (persistence/storageClassName) sont injectées pour utiliser `longhorn`.
- Changez les mots de passe par défaut dans les manifests avant production (`adminPassword`).
- Vous pouvez pinner `targetRevision` (chart version) dans les Applications pour plus de stabilité.

Ressources déployées
- `kube-prometheus-stack` (Prometheus, Alertmanager, Grafana, exporters, kube-state-metrics)
- Optionnel : Chart Grafana standalone (si souhaité)

Si vous voulez que je pousse une PR, que je pinne des versions de chart, ou que j'ajoute des dashboards/datasources gérés par config-as-code, dites-le.
