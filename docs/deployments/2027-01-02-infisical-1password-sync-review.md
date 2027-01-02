# Infisical and 1Password sync review

Read-only investigation on 2027-01-02. No sync, Connect server or credential
was created or changed by this review.

## What the integration does

The supported ongoing direction is **Infisical → 1Password**. A separate
initial or manual import can read 1Password into Infisical, with a selected
conflict policy. This is not continuous two-master conflict reconciliation.
Infisical's [sync overview](https://infisical.com/docs/integrations/secret-syncs/overview)
identifies Infisical as the source of truth; changes made directly at a synced
destination may be overwritten by a later source sync.

The [1Password integration](https://infisical.com/docs/integrations/secret-syncs/1password)
maps a source environment/folder to a destination vault through a Connect
server and token. Each key becomes an API Credential item, matched by title,
with its value in the configured field label. The initial import can prioritize
Infisical or 1Password on conflict. Key schemas restrict managed names, and
the deletion setting can retain destination-only items.

## Exact v0.167.32 behavior

Source review of the pinned running version confirmed:

| Behavior | Exact implementation |
| --- | --- |
| Continuous export | `syncSecrets` creates/updates matching API Credential items using key/title and the selected value field; other fields are preserved on update |
| Import | `getSecrets` reads API Credential items having a nonempty matching value field; explicit `/import-secrets` is available |
| Duplicate titles | The exporter records duplicates; normal deletion processing can remove duplicates matching the schema |
| Source deletion | If deletion is enabled, matching destination items absent from Infisical are deleted; `disableSecretDeletion=true` skips that processing |
| Deleting the sync | `removeSecrets=false` is the route default; explicit removal can delete exported destination values |
| Rotation | Copying an updated value updates the destination field. Sync itself does not rotate the external database/service account or prove consumer cutover |
| Plan class | `OnePass` is `SecretSyncPlanType.Regular`, rather than Enterprise. The generic organization sync-count limit still applies if configured |

The live `GET /api/v1/secret-syncs/options` returned a 1Password option with
`canImportSecrets=true` and `canRemoveSecretsOnDeletion=true`. Live
`GET /api/v1/app-connections/1password` returned zero configured connections.
No authenticated Connect destination exists in Infisical for an end-to-end
sync test. Do not claim sync creation or 1Password writes have been validated.

This regular integration does not require the Enterprise custom-RBAC feature
that blocked the old scoped design. Its API class is suitable for evaluating
under CE; it does not require requesting the excluded non-commercial Homelab
license. Separately, 1Password's current
[Connect management documentation](https://www.1password.dev/connect/manage-connect)
says all customers have unlimited Connect access. Connect cannot access the
built-in `Private`/Personal/Employee vault or default Shared vault.

Exact source references:
[1Password sync functions](https://github.com/Infisical/infisical/blob/v0.167.32/backend/src/services/secret-sync/1password/1password-sync-fns.ts),
[plan classification](https://github.com/Infisical/infisical/blob/v0.167.32/backend/src/services/secret-sync/secret-sync-maps.ts),
[import/removal options](https://github.com/Infisical/infisical/blob/v0.167.32/backend/src/services/secret-sync/1password/1password-sync-schemas.ts),
[generic route deletion default](https://github.com/Infisical/infisical/blob/v0.167.32/backend/src/server/routes/v1/secret-sync-routers/secret-sync-endpoints.ts).

## Recommendation for this lab

Keep bootstrap, master administrator and Infisical-access recovery custody
independent of Infisical. The existing human-controlled recovery write/readback
path cannot be replaced by a sync that needs Infisical itself to run. The
`Private` admin Logins are also outside Connect's supported vault scope and
the integration only manages API Credential items.

An optional later runtime-secret mirror can reduce manual backup writes: use a
dedicated user-created 1Password vault holding only mirrored application
secrets, a narrowly scoped Connect token, source folders specifically selected
for recovery copies, an unmistakable key prefix, deletion disabled and manual
first sync after inspecting its plan. Keep Infisical authoritative and edit
those values there. Do not connect the existing `Homelab` recovery vault,
which contains independent bootstrap and machine-access credentials, to an
Infisical-controlled read/write token. A compromised Infisical connection would
otherwise reach the recovery material it is supposed to recover from.

Before adopting that optional mirror, test key collisions, update, source
deletion, sync deletion, destination edits, token revoke and a restore while
Infisical is unavailable using synthetic values. This is a recommendation,
not an enabled configuration. The current production boundary and credential
mapping remain in
[`2027-01-02-infisical-ce-project-boundary-canary.md`](2027-01-02-infisical-ce-project-boundary-canary.md).

This private Markdown is the human/AI decision record. Public app docs do not
change because no runtime or user-facing behavior changed in this review.
