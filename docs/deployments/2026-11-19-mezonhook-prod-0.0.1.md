# MezonHook `prod-0.0.1` first GitOps release

Status: complete

The protected source tag `prod-0.0.1` points at
`0f4d8ddfa6ba33e4eb504ef33071471755cb72ca`. App pipeline `33` built the
Linux AMD64 image on `homelab-ci-build`, performed the container HTTP smoke,
published the immutable digest, updated `homelab-ops/main`, and created the
protected `mezonhook-prod-0.0.1` receipt.

Ops pipeline `35` ran only the MezonHook validation, deployment, and external
verification jobs on `homelab-cd-production`. Migration was disabled. The
desired and running service image both resolved to:

```text
registry-gitlab.dungxbuif.com/homelab/mezonhook@sha256:874bf1d21edea64a211babf5473f898d1a4dc3ce2ff7cb0a22374780ea3d7f57
```

The production route `https://mezonhook.dungxbuif.com/` returned HTTP 200 with
`text/html` after rollout. Swarm retained rollback-on-update-failure.

The app has no runtime deployment secret and no database migration. The
webhook URL/token is browser-session input and is not stored in the container
or GitLab CI.
