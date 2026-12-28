# IAM · Périmètre du membre 1

Le module actif v2 déclare les rôles techniques activity, process et timer. Vérifier ensemble [les politiques](v2/rights.json.tftpl) et [la limite](../../access-v2/CloudGuardV2Boundary.json). Les JSON de access-v2 sont des modèles. Leur présence ne prouve pas leur attribution dans AWS.

Le dossier personas est un exemple historique. business_roles.tf.disabled est volontairement désactivé. Ne pas le renommer en .tf. Les acteurs du pilote M2 utilisent une définition distincte à intégrer après revue. Ne pas créer de doublons dans IAM.

Pour les accès humains, une identité par personne avec MFA. Séparer lecture, administration temporaire et exécution applicative. Les accès d’équipe ne donnent pas automatiquement accès au backend.

Voir [le guide du pilote](../../INFRA-V2.md).
