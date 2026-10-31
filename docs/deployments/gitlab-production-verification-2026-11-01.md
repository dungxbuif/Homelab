# GitLab production verification — 2026-11-01

## Intended behavior

The new GitLab VM must preserve the old instance's operator paths: HTTPS,
Git-over-HTTPS, Git SSH on port `2222`, Registry authentication, and the
backup/restore path. The Pi5 LAN edge must proxy Git SSH to the active Swarm
GitLab service instead of accepting and closing the TCP connection.

## Technical decision

- Add the GitLab SSH TCP route to the declarative edge catalog and generated
  Pi5 Traefik file.
- Keep the existing HTTPS route and VPS Rathole tunnel unchanged.
- Verify the TCP route with a non-mutating SSH handshake before attempting a
  production write smoke test.
- Do not alter GitLab data or backup sets during route verification.

## Verification plan

- Route contract renders the `gitlab-ssh` TCP router and points it to
  `tasks.gitlab_gitlab:22`.
- Pi5 Traefik accepts `:2222` and the GitLab SSH endpoint reaches the active
  VM120 task.
- HTTPS sign-in, Git metadata read, Registry `/v2/`, and Git SSH handshake are
  checked from the operator workstation.
- A later write smoke test must use a throwaway project and an explicitly
  scoped, time-limited GitLab token; it must delete the project on every exit.
