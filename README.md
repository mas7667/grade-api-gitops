# Grade API — dépôt GitOps

Source de vérité Kubernetes pour le déploiement de `mas7667/kubernetes_cicd` par Argo CD.

## Contenu

- Deployment avec deux réplicas et stratégie RollingUpdate
- Image GHCR immuable, mise à jour par SHA de commit
- Probes HTTP de disponibilité et de vie sur `/health`
- Limites et demandes CPU/mémoire
- Exécution non privilégiée, système de fichiers racine en lecture seule et capacités Linux supprimées
- Service interne ClusterIP sur le port 80

## Vérification

```bash
kubectl apply --dry-run=client -f deployment.yaml
```

Le secret `ghcr-secret` doit être créé dans le namespace cible lorsque l’image GHCR est privée.
