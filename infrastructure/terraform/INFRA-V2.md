# CloudGuard-ML · Exploitation du socle AWS

Le nom public V1 et les identifiants techniques v2 coexistent. Conserver les noms déployés. Le compte de laboratoire se termine par 1754, en eu-west-1. Les chemins ci-dessous partent de la racine du dépôt. Les commandes utilisent Bash ou WSL.

## Contrôles sans déploiement

```bash
python3 infrastructure/terraform/infra.py check
```

Sur un poste autorisé, choisir son profil personnel. Contrôler le compte avant l’initialisation. Arrêter en cas de demande de migration, de mauvais workspace ou de ressource inattendue.

```bash
export AWS_PROFILE="${AWS_PROFILE:-cloudguard-tf}" AWS_REGION=eu-west-1
aws sts get-caller-identity
terraform -chdir=infrastructure/terraform init -input=false -lockfile=readonly
terraform -chdir=infrastructure/terraform workspace show
terraform -chdir=infrastructure/terraform state list
```

Utiliser le workspace default et la clé cloudguard/dev/network/terraform.tfstate dans le backend S3 existant. L’état peut contenir plus de ressources que cette branche. Avant tout plan connecté, retrouver la révision effectivement déployée, y compris les extensions M2 et les archives approuvées. Ne jamais supprimer une protection ou remplacer l’état pour faire passer un plan.

## Lots du socle

Le lot base a initialement ajouté 28 ressources après le réseau et l’audit. Ce chiffre historique ne constitue pas une attente de redéploiement.

| Lot | Périmètre |
|---|---|
| 18 ressources S3 | processed, ml, ground-truth, avec blocage public, TLS, chiffrement, versioning et abandon des envois incomplets après 7 jours. Aucune expiration des objets terminés |
| 6 ressources IAM | Trois rôles techniques et leurs politiques intégrées pour le calendrier, la fonction d’activité et le traitement |
| 2 groupes CloudWatch Logs | Rétention de sept jours pour les futures fonctions |
| 2 ressources analytiques | Base vide Glue cloudguard_dev_v2 et groupe Athena cloudguard-dev-v2 avec résultats chiffrés dans processed/results/ et limite de 10 Mio par requête |

## Identités et surveillance

Les politiques dans access-v2 sont des modèles propres au compte. Réserver la limite CloudGuardV2Boundary aux rôles prévus. Distinguer les droits de lecture des autorisations temporaires de mise en place, de surveillance, de raccordement des fonctions et du pilote. Vérifier les droits effectifs dans IAM et retirer les autorisations de création après validation. Ne jamais diffuser de clés ni de codes MFA.

Le fichier management_override.tf est déjà actif. Le trail cloudguard-dev-objects collecte les événements de gestion et les services globaux en mode multirégion ainsi que les lectures et écritures des cinq buckets métier. Le traitement est limité à eu-west-1. Les journaux bruts sont versionnés. La validation d’intégrité ne les rend pas immuables.

Le fichier v2_boundary_override.tf est déjà actif pour le rôle EC2. Voir les [contrôles du SOC](SOC.md).

### Interfaces à remettre aux développeurs

Chaque membre utilise une identité individuelle et MFA. Les profils Team sont des modèles de permissions à affecter séparément par une personne habilitée. Ils ne créent pas d’utilisateurs. Aucun accès au backend Terraform. Les utilisateurs Athena du même workgroup peuvent voir des résultats communs.

| Équipe | Accès prévu |
|---|---|
| TeamSimulation | Écriture dans ground-truth/labels/ et invocation de la future fonction activity |
| TeamMonitoring | Journaux CloudTrail bruts en lecture et groupes CloudWatch |
| TeamAthena | Consultation de processed/events/ et travail SQL dans le groupe Athena. La table attend le schéma fourni par l’équipe |
| TeamML | Lecture des étiquettes pour évaluation et lecture/écriture dans ml/lab/. Les données d’entraînement devront venir de Wazuh |

Le calendrier est désactivé à sa création. Pour activer le raccordement uniquement lorsque les développeurs ont fourni les deux archives Python 3.12, placer dans `modules/cloudguard_audit/v2/code/` sous le dossier Terraform les fichiers suivants.

- activity.zip contient activity.py à la racine avec le point d’entrée activity.handler. Variables OWNER et TARGET. Droit limité à shared/lab/cloudguard/.
- process.zip contient process.py avec process.handler. Variables OWNER, RAW, DEST et ALLOWED. Accès aux fichiers CloudTrail régionaux et écriture sous processed/events/. Le traitement ne reçoit pas les journaux déjà livrés.

Ces interfaces correspondent à la version de base sur main. Le mode wiring initial ajoute deux fonctions, une autorisation d’invocation, une notification et un calendrier désactivé. La variante multi-acteurs M2 nécessite aussi ses définitions IAM, ses paramètres et le mode simulation. Ne pas mélanger les deux versions. Les ZIP sont exclus de Git. Conserver leur provenance et leur empreinte avec le dossier de livraison.

## GitHub Actions

Le workflow du paquet effectue la vérification Terraform sur demande ou en pull request sans identifiants AWS et sans déploiement. Il ne s’exécute qu’après publication sur GitHub. Contrôler git status et indexer les fichiers choisis explicitement. Exclure les archives, copies désactivées de l’ancien exemple, plans, états, secrets et fichiers de variables locaux. Les paramètres et numéros de compte du kit sont spécifiques au projet.
