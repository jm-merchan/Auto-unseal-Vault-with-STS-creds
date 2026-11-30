# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A lab, not an application: four self-contained Jupyter notebooks (Bash kernel, no Python) that each stand up a 3-node Vault Enterprise **2.2.2** HA Raft cluster on Minikube (Helm chart `hashicorp/vault`) and prove AWS KMS auto-unseal with **temporary STS credentials**, by AssumeRole, OIDC federation or IAM Roles Anywhere. There is no build, lint, or test suite; "running" means executing the cells top to bottom against real AWS and a local cluster. See `README.md` for the user-facing summary.

| Notebook | Credential path | Minikube profile | AWS provisioning |
| --- | --- | --- | --- |
| `Auto_unseal_AWS_AssumeRole_STS.ipynb` | IAM user → `sts:AssumeRole` via shared credentials profile | `workshop-assume-role` | `aws` CLI |
| `Auto_unseal_AWS_WebIdentity_OIDC.ipynb` | projected ServiceAccount JWT → `AssumeRoleWithWebIdentity` | `workshop-oidc` (proxy port 8001) | `aws` CLI |
| `Auto_unseal_AWS_WebIdentity_OIDC_Terraform.ipynb` | same | `workshop-oidc-tf` (proxy port 8002) | Terraform generated into `$WORKDIR/terraform` |
| `Auto_unseal_AWS_RolesAnywhere_X509.ipynb` | X.509 client cert → Roles Anywhere `CreateSession`, via `aws_signing_helper serve` sidecar | `workshop-roles-anywhere` | `aws` CLI + `openssl` CA |

All four use namespace `vault`, Helm release `vault` (pods `vault-0..2`), region `eu-west-3`, their own AWS resource names and their own `/tmp` workdir. The two OIDC notebooks share one ngrok domain and IAM allows one OIDC provider per issuer URL, so they cannot be live at the same time.

## Running

- Kernel: `bash_kernel` installed in `.venv` (`python3 -m venv .venv && .venv/bin/pip install jupyterlab bash_kernel && .venv/bin/python -m bash_kernel.install --sys-prefix`). Headless run: `.venv/bin/jupyter nbconvert --to notebook --execute --inplace <notebook>`.
- CLIs: `aws`, `kubectl`, `minikube` (must be `--driver=podman`; the Podman machine has to be running), `helm`, `jq`, `openssl`, `ngrok` (OIDC), `terraform` (third notebook).
- Secret inputs in the repo root, git-ignored, never to be printed: `vault.hclic` and `vault_test_accessKeys.csv` (admin key; provisioning only).
- Provisioning and cleanup cells create and delete real IAM, KMS and cluster resources. Do not execute them unless asked. Cleanup is local first, then AWS; KMS keys can only be scheduled for deletion (7 days).
- The renewal probe blocks for `PROBE_MINUTES` (35 for AssumeRole and Roles Anywhere, 75 for Web Identity). The host must stay awake; the tunnel must stay up for the OIDC notebooks.

## Notebook conventions

- The kernel is an interactive bash that receives cells line by line, so `set -e` at top level would kill it. Multi-step cells are wrapped in `( set -euo pipefail; … )`: the subshell fails fast and gives the cell a non-zero status. Anything later cells need (`KMS_KEY_ID`, `ROLE_ARN`) is exported at top level, outside the subshell.
- The parameter cell defines the helpers used everywhere: `retry` (30 × 5 s, for IAM propagation, pod start-up and Raft leader election), `k` (kubectl pinned to the notebook's context and namespace) and `v` (vault CLI in `vault-0` with the root token from `$WORKDIR/init.json`). It starts with `set +m` to keep job-control noise out of cell output.
- Cleanup cells derive what they delete from names, not from kernel state, so they work after a kernel restart once the parameter cell has run.
- Keep the notebooks structurally identical; the Deploy/Init/Probe/CloudTrail cells differ only in the seal and identity settings.
- To read notebook code without outputs, dump cell sources with `jq -r '.cells[].source | join("")'`.

## Findings the notebooks encode

Vault 2.2.2 ships `awskms/v4` v4.0.4 and `awsutil/v2` v2.1.2 on AWS SDK for Go v2 (v1 is gone). In that release the seal stanza's identity parameters only *customize* a credential provider that the SDK builds from its own configuration; they do not create one. Keep code and prose consistent with this:

- **AssumeRole:** the seal sets `shared_creds_filename` and `shared_creds_profile`; the profile carries `role_arn` + `source_profile=default`, and `[default]` in the same mounted file holds the bootstrap user's key. `role_arn` in the seal stanza makes `awsutil` send `ExternalId=""`, which STS rejects; without `role_arn` in the profile, KMS is called as the IAM user and denied. Sessions last 15 minutes (no duration is set).
- **Web Identity:** the pod carries `AWS_ROLE_ARN`, `AWS_ROLE_SESSION_NAME`, `AWS_WEB_IDENTITY_TOKEN_FILE` (projected ServiceAccount token, audience `sts.amazonaws.com`); the seal stanza has only `region` and `kms_key_id`. `role_arn` + `web_identity_token_file` in the stanza alone fail: the SDK falls through to EC2 IMDS and Vault exits with `error fetching AWS KMS wrapping key information`. Sessions last one hour.
- **Roles Anywhere:** `public.ecr.aws/rolesanywhere/credential-helper` runs as a native sidecar (init container with `restartPolicy: Always`, so it is serving before Vault starts) with the client cert and key mounted only into it. The Vault container gets `AWS_EC2_METADATA_SERVICE_ENDPOINT=http://127.0.0.1:9911`, so the SDK's IMDS fallback picks up the role credentials; the seal stanza has only `region` and `kms_key_id`. The role trusts `rolesanywhere.amazonaws.com`, pinned to the trust anchor ARN and to CN `vault`. Sessions are capped at 15 minutes by the profile and `--session-duration`. With the sidecar, `kubectl exec` needs `-c vault`.
- The Minikube API server is started with `service-account-issuer` / `service-account-jwks-uri` pointing at the ngrok domain. `kubectl proxy` is restricted with `--accept-paths` to the discovery and JWKS paths, so the tunnel does not expose the rest of the API. No thumbprint is passed when creating the IAM OIDC provider; IAM fetches the discovery document itself, so the tunnel must be up first.
- Only `vault-0` is initialized (`-recovery-shares=1 -recovery-threshold=1`); the others join through `retry_join` and must never be initialized separately.
- Renewal proof: one write per minute to `kv-sealwrap/` (enabled with `-seal-wrap`, so each write calls KMS) past the session lifetime with zero pod restarts, then CloudTrail KMS events grouped by `ASIA…` access key. Pod restarts also mint new keys, hence the restart check.
- The KMS key policy alone grants the role `kms:Encrypt`, `kms:Decrypt`, `kms:DescribeKey` (same account, so no identity policy is needed).
