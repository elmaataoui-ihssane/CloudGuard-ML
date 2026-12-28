# CloudGuard-ML V1

CloudGuard-ML studies unusual access to synthetic documents in Amazon S3. The project compares rule-based alerts in Wazuh with machine learning predictions derived from the same audit events.

## AWS pilot

The pilot runs in **eu-west-1 (Ireland)**. It includes five private S3 buckets for documents, a multi-Region CloudTrail trail, separate storage for security data, and one private EC2 instance for the security operations center (SOC). Terraform manages the infrastructure using a separate S3 backend.

| Component | Current scope |
|---|---|
| AWS infrastructure | Terraform, private networking, S3 storage, CloudTrail, IAM, CloudWatch log groups, Athena workgroup and Glue database |
| Activity and processing | Terraform expects two Python packages from M2. The schedule starts disabled |
| SOC | Private EC2 host provisioned. Wazuh ingestion, ML and dashboards require separate application validation |

## Architecture

Solid arrows show the verified S3 audit path. Dashed arrows show intended integrations that require application code or end-to-end verification.

```mermaid
flowchart TD
    Scheduler[EventBridge Scheduler] -.-> Activity[Activity Lambda]
    Activity -.-> Docs[Private S3 document buckets]
    Docs --> Trail[CloudTrail]
    Trail --> Raw[S3 raw logs]
    Raw -.-> Processor[Processing Lambda]
    Processor -.-> Clean[S3 processed logs]
    Clean -.-> Athena[Athena]
    Activity -.-> CW[CloudWatch Logs]
    Processor -.-> CW
    Raw -.->|Native CloudTrail integration| W[Wazuh on private EC2]
    W -.-> Index[Wazuh Indexer]
    Index -.-> P[Python feature extraction]
    P -.-> ML[ML models]
    ML -.->|Predictions| W
    ML -.-> Artifacts[S3 models and metrics]
    Artifacts -.-> Dashboard[Streamlit evaluation]
    Truth[S3 independent labels] -.-> Dashboard
```

The ML pipeline must extract training events from the Wazuh Indexer, including ordinary activity and alerts. Athena supports separate analysis. Keep ground-truth labels separate from input features.

## Team Responsibilities

| Member | Responsibility |
|---|---|
| M1 | Infrastructure and Cloud Engineering |
| M2 | Activity simulation, CloudTrail processing and Wazuh data extraction |
| M3 | Machine Learning |
| M4 | Wazuh Integration and Detection |
| M5 | Evaluation and Streamlit Dashboard |

## Getting started

1. Request individual AWS access for your task and enable MFA. Never share passwords, access keys, session tokens or MFA codes.
2. Read the [infrastructure handoff](infrastructure/README.md) for resources, integration contracts and deployment checks.
3. Use synthetic data only. Keep secrets, state files, saved plans and raw logs out of Git.

## Data pipeline handoff

The contract below describes this branch. The multi-actor experiment was run from a separate revision. Merge the matching IAM and application changes before reproducing it against the shared state.

M2 supplies two Python 3.12 archives to the [Terraform integration module](infrastructure/terraform/modules/cloudguard_audit/v2/main.tf). The delivery directory is `infrastructure/terraform/modules/cloudguard_audit/v2/code/`. Keep the archives out of Git.

| Archive | Handler | Access contract |
|---|---|---|
| activity.zip | activity.handler | Read and write synthetic documents under `shared/lab/cloudguard/` |
| process.zip | process.handler | Read the Irish CloudTrail files from raw storage and write normalized records under `processed/events/` |

The activity role is scoped to one prefix. CloudTrail monitors all five document buckets. M2 and M4 should verify that a test event reaches the Wazuh Indexer before building five-minute UTC windows by identity. M3 receives features and labels separately.

## Validation

The [infrastructure workflow](.github/workflows/cloudguard-infra-v2.yml) runs Terraform checks without AWS credentials. The [DevSecOps workflow](.github/workflows/devsecops.yml) checks configurations, secrets and container security. See [Actions](https://github.com/elmaataoui-ihssane/CloudGuard-ML/actions) for current results. Passing infrastructure checks alone does not verify the application pipeline.

## Collaboration

Use a fork and a dedicated feature branch. Document the component, its permissions and the checks performed, then open a pull request against main.
