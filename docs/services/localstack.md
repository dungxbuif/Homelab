---
type: Service
title: LocalStack
description: LocalStack Community 3.8.1 AWS emulator for SAA-C03 labs, Compose on VM100, LAN-only at 10.10.0.31:4566
generated:
  by: claude-code/fable-5.1
  at: "2026-11-02T15:40:00+07:00"
stale_after: "2027-01-31T00:00:00+07:00"
lifecycle: lab
class: lab
owner: dungxbuif
deployed_revision: "localstack/localstack:3.8.1@sha256:b279c01f4cfb8f985a482e4014cabc1e2697b9d7a6c8c8db2e40f4d9f93687c7"
---

# LocalStack

## Summary

AWS API emulator used by the SAA-C03 study labs in
`secondbrain/studying/aws-saa/labs/localstack/lab-*`. Runs 24/7 so the Mac does
not need Docker for AWS practice. Class `lab`, status `lab`; data may be lost.

## Source

| Field | Value |
|---|---|
| Upstream | https://github.com/localstack/localstack |
| Pinned version | `localstack/localstack:3.8.1@sha256:b279c01f…` (Community/Hobby; no auth token) |
| Deploy source | `homelab-ops/automation/stacks/localstack/docker-compose.yml` → `/opt/apps/localstack/` on VM100. **Deployed by hand on 2026-11-02 (rsync + `docker compose up`); not enrolled in the stacks catalog / CI apply yet — see `docs/research/2026-11-02-iac-route-and-stack-apply.md`** |

## Runtime

| Field | Value |
|---|---|
| Host | VM100, Compose project `localstack`, container `localstack-main` |
| Exposure | **LAN only**, published on `10.10.0.31:4566` (no Traefik route; not an HTTP app) |
| Limits | 2 CPU / 3 GiB |
| Privileged | no, but mounts `/var/run/docker.sock` for Lambda executors (gate G2 exception, lab class) |
| Network | `localstack-net` (Lambda containers join it) |

## Coverage

Hobby tier emulates IAM, STS, KMS, EC2 (API only), S3, DynamoDB, SQS, SNS,
Kinesis, EventBridge, Lambda, API Gateway REST, Step Functions, Route 53,
CloudWatch, Config, Secrets Manager, SSM, ACM, CloudFormation. It does **not**
emulate ELB/ALB, Auto Scaling, RDS, ElastiCache, CloudFront, Organizations,
EFS, CloudTrail. Those are practised on real AWS; see
`secondbrain/studying/lab-coverage-matrix.md`.

## Use from the Mac

```bash
export AWS_ENDPOINT_URL=http://10.10.0.31:4566 AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1
```

```bash
curl -s http://10.10.0.31:4566/_localstack/health
```

Or run commands inside the container: `ssh vm100 docker exec localstack-main awslocal s3 ls`.

## Data

| Store | Name | Backup class | RPO / RTO |
|---|---|---|---|
| Bind | `/opt/apps/localstack/data` (PERSISTENCE=1) | none | lab, may be lost; `docker compose down -v` is a valid reset |

## Operations

- Logs: `docker logs localstack-main`. Reset all state: `cd /opt/apps/localstack && docker compose down && rm -rf data/* && docker compose up -d`.
- Verified 2026-11-02: health endpoint lists services `available`; S3 `mb/ls/rb` smoke OK.

## Gate status

| Gate | State | Evidence / exception |
|---|---|---|
| G1 Build | pass | digest pinned |
| G2 Security | exception | docker.sock mount, lab class, LAN only |
| G3 Runtime | pass | Compose file in homelab-ops |
| G4 Data | pass | lab: data may be lost |
| G7 Docs | pass | this doc |
