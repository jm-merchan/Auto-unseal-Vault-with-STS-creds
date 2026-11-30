# Vault auto-unseal with temporary AWS credentials

Four Bash notebooks that prove **Vault Enterprise 2.2.2** can auto-unseal with AWS KMS using short-lived STS credentials, by assuming a role, by OIDC federation or with an X.509 certificate, and that it renews them without a restart.

| Notebook | How Vault gets credentials | Long-lived secret in the cluster |
| --- | --- | --- |
| [Auto_unseal_AWS_AssumeRole_STS.ipynb](Auto_unseal_AWS_AssumeRole_STS.ipynb) | `sts:AssumeRole` from a shared credentials profile | Key of an IAM user that can only assume the role |
| [Auto_unseal_AWS_WebIdentity_OIDC.ipynb](Auto_unseal_AWS_WebIdentity_OIDC.ipynb) | `sts:AssumeRoleWithWebIdentity` with the pod's ServiceAccount token | None |
| [Auto_unseal_AWS_WebIdentity_OIDC_Terraform.ipynb](Auto_unseal_AWS_WebIdentity_OIDC_Terraform.ipynb) | Same, with the AWS side managed by Terraform | None |
| [Auto_unseal_AWS_RolesAnywhere_X509.ipynb](Auto_unseal_AWS_RolesAnywhere_X509.ipynb) | IAM Roles Anywhere session, served to Vault by AWS's credential helper sidecar | Client certificate and key (sidecar only) |

> **Not limited to Enterprise.** AWS KMS auto-unseal and the credential handling shown here are also part of Vault Community Edition. The notebooks were run only on Enterprise 2.2.2; on Community, swap the image for `hashicorp/vault` and drop the license Secret. The renewal probe relies on seal wrap, an Enterprise feature, so on Community use the CloudTrail listing as the renewal evidence instead.

Each notebook provisions AWS, deploys a 3-node Raft cluster on Minikube with Helm, initializes it, restarts a node to show it unseals by itself, writes to a seal-wrapped mount past the STS session lifetime, lists the KMS calls from CloudTrail, and removes everything it created.

## What 2.2.2 needs

The seal stanza only names the region and the key (plus the profile, for AssumeRole). The identity comes from standard AWS SDK configuration:

- **AssumeRole:** a profile with `role_arn` and `source_profile` in the shared credentials file. `role_arn` in the seal stanza fails (STS rejects an empty `ExternalId`).
- **Web Identity:** `AWS_ROLE_ARN` and `AWS_WEB_IDENTITY_TOKEN_FILE` on the pod. `role_arn` + `web_identity_token_file` in the seal stanza alone fail (Vault falls through to EC2 IMDS and exits).
- **Roles Anywhere:** `AWS_EC2_METADATA_SERVICE_ENDPOINT` pointing at the `aws_signing_helper serve` sidecar. Vault itself needs no Roles Anywhere support.

## Run

Requirements: `aws`, `kubectl`, `minikube` with Podman, `helm`, `jq`, `openssl`; `ngrok` with a reserved domain for the OIDC notebooks; `terraform` for the third. Place next to the notebooks (both git-ignored):

- `vault.hclic`: Vault Enterprise license.
- `vault_test_accessKeys.csv`: access key of an AWS admin, as downloaded from the console. Used only to provision; never mounted into Vault.

The notebooks use the Bash Jupyter kernel:

```bash
python3 -m venv .venv
.venv/bin/pip install jupyterlab bash_kernel
.venv/bin/python -m bash_kernel.install --sys-prefix
.venv/bin/jupyter lab
```

Run the cells top to bottom. The renewal probe takes 35 minutes (AssumeRole, Roles Anywhere) or 75 minutes (Web Identity); lower `PROBE_MINUTES` to skip the wait. The OIDC notebooks share one ngrok domain, so finish and clean up one before starting the other.
