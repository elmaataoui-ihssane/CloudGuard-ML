# CloudGuard-ML · Infrastructure AWS du pilote

Depuis la racine du dépôt, utiliser Python 3, Terraform 1.10 ou ultérieur dans la série 1.x et AWS CLI v2 pour les lectures AWS. La CI utilise la version indiquée dans [le workflow](../../.github/workflows/cloudguard-infra-v2.yml).

1. Lire le [guide d’exploitation](INFRA-V2.md) et les [contrôles du serveur privé](SOC.md).
2. Exécuter `python3 infrastructure/terraform/infra.py check` pour les tests hors compte AWS sur une copie temporaire. Le téléchargement initial du fournisseur peut nécessiter Internet.
3. Comparer la branche avec le dernier déploiement avant tout plan connecté. La version de base de ce dépôt ne décrit pas les rôles supplémentaires du simulateur M2. Conserver le même état distant et les deux archives Lambda vérifiées pour un environnement raccordé.

Le réseau de base utilise 10.42.0.0/16 avec le sous-réseau pilote 10.42.10.0/24. Le module SOC utilise 10.42.20.0/24. Les modules d’audit et SOC sont activés par le pilote. Une commande Terraform sans les options du projet peut donc proposer des suppressions. Ne jamais contourner un refus du script.

Le dossier bootstrap-s3 appartient à la migration initiale. Ne pas relancer cette migration pour rejoindre le projet. Conserver le fichier de verrouillage du fournisseur dans Git et les états, profils, données et archives hors Git.
