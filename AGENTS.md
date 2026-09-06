# Kubernetes Tools — Directives de l'Agent

> [!NOTE]
> Ce dépôt (`kubernetes-tools`) servait historiquement d'orchestrateur partiel (App-of-Apps) pour les outils de monitoring et Sealed Secrets.
> 
> **Statut actuel** :
> 1. Toutes les applications d'infrastructure sont désormais centralisées dans le **Control Repository [`home-lab`](file:///home/julien/projects/home-lab/)**.
> 2. La stack de monitoring est déclarée via ArgoCD dans `home-lab/kubernetes/primitives/argocd/applications/monitoring-*.yaml` et prend ses sources dans [`k8s-metrics`](file:///home/julien/projects/k8s/k8s-metrics/).
> 3. Le contrôleur `sealed-secrets` est géré directement par `home-lab/kubernetes/primitives/argocd/applications/sealed-secrets.yaml`.
> 
> Tout nouvel outillage transverse doit être ajouté de préférence dans [`home-lab`](file:///home/julien/projects/home-lab/) (sous `scripts/` ou `kubernetes/primitives/`).
