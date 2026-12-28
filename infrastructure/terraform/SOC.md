# SOC privé · Exploitation M1

Le mode pilot du script infra.py fixe m7i-flex.large. Le défaut historique xlarge du module ne décrit pas le pilote. Ne pas lancer soc.py deploy sur la pile partagée.



Le mode pilot réutilise le module SOC du clone, garde l’audit et demande une seule m7i-flex.large, Ubuntu, 80 Gio gp3 chiffrés, IMDSv2, sans IP publique ni port entrant. Cette taille permet de vérifier la connectivité. Elle est en dessous des 4 vCPU recommandés pour la pile Wazuh complète. L’outil ne passe jamais en Paid Plan.

Attribuer CloudGuardPilotRead, vérifier dans la console Free Tier la capacité du compte à créer les endpoints et la disponibilité en eu-west-1a. Vérifier la consommation de crédits avant toute confirmation. Les deux endpoints privés d’interface SSM et le volume peuvent rester facturables même après l'arrêt. L’arrêt systemd au bout de 8 h est un mécanisme de secours sans garantie de plafond.

```bash

export AWS_PROFILE="${AWS_PROFILE:-cloudguard-tf}" AWS_REGION=eu-west-1
id=$(terraform -chdir=infrastructure/terraform output -raw soc_instance_id)
aws ec2 describe-instances --instance-ids "$id" --query 'Reservations[].Instances[].{State:State.Name,Private:PrivateIpAddress,Public:PublicIpAddress,IMDS:MetadataOptions.HttpTokens}' --output table
aws ssm describe-instance-information --filters "Key=InstanceIds,Values=$id" --query 'InstanceInformationList[].PingStatus' --output text
```

Attendre Online sans IP publique. L’hôte lit les objets CloudTrail bruts par son rôle EC2. Ce module ne gère pas l’installation applicative. L’hôte n’a aucune route Internet. Prévoir une image préparée ou une livraison privée vérifiée avant l'installation. Le rôle actuel se limite à SSM et aux logs. Un conteneur ne doit pas recevoir de clés statiques. Une session SSM d’administration ne remplace pas un accès applicatif d’équipe.


Pour vérifier le minuteur sur EC2 via SSM, utiliser `systemctl list-timers --all cloudguard-stop.timer`. Ne pas le tester dans CloudShell. Consulter [le guide](INFRA-V2.md) avant toute opération.
