# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.0] - 2026-12-29

### Added
- bump Stalwart app image to v1.4.0



## [1.4.1] - 2026-12-22

### Fixed
- bump Stalwart app image to v1.3.2



## [1.4.0] - 2026-12-19

### Added
- add apply.extraPlan for db-backed settings ([#49](https://github.com/kgrubb/stalwart-helm-chart/pull/49))
  - add `apply.extraPlan`, rendered one line per item after `InMemoryStore` and `Coordinator`
  - allow it in the values schema and document it in the readme
  - cover it in the ha ci fixture
- add apply.extraPlan for db-backed settings



## [1.3.1] - 2026-12-17

### Fixed
- bump Stalwart app image to v1.3.1



## [1.3.0] - 2026-12-14

### Added
- bump Stalwart app image to v1.3.0



## [1.2.4] - 2026-12-08

### Fixed
- bump Stalwart app image to v1.2.4



## [1.2.3] - 2026-12-04

### Fixed
- bump Stalwart app image to v1.2.3



## [1.2.2] - 2026-12-01

### Fixed
- bump Stalwart app image to v1.2.2



## [1.2.1] - 2026-11-26

### Fixed
- bump Stalwart app image to v1.2.1



## [1.2.0] - 2026-11-24

### Added
- bump Stalwart app image to v1.2.0



## [1.1.1] - 2026-11-17

### Fixed
- bump Stalwart app image to v1.1.1



## [1.1.0] - 2026-11-10

### Added
- bump Stalwart app image to v1.1.0



## [1.0.7] - 2026-11-05

### Fixed
- bump Stalwart app image to v1.0.3



## [1.0.6] - 2026-11-03

### Fixed
- bump Stalwart app image to v1.0.2



## [1.0.5] - 2026-10-29

### Fixed
- bump Stalwart app image to v1.0.1



## [1.0.4] - 2026-10-29

### Fixed
- apply wait uses in-cluster Service ([#47](https://github.com/kgrubb/stalwart-helm-chart/pull/47))
  - apply / health wait always hits the in-cluster Service, ignoring `apply.apiUrl`
  - pin apply CLI to 1.0.14 (1.0.13 blows up on server v1.0.0 schema `sieve`)
- pin apply CLI to 1.0.14
- wait for apply on in-cluster Service



## [1.0.3] - 2026-10-29

### Fixed
- drain PDBs before v1Migrate scale-to-0 ([#46](https://github.com/kgrubb/stalwart-helm-chart/pull/46))
  - delete release PodDisruptionBudgets before scale-to-0 so migrate-prepare can stop mail
  - re-assert replicas=0 and fail if server pods remain
  - grant hooks Role `policy/poddisruptionbudgets` delete
- drain PDBs before v1Migrate scale-to-0



## [1.0.2] - 2026-10-29

### Fixed
- complete v1Migrate answers and clear state dir safely ([#45](https://github.com/kgrubb/stalwart-helm-chart/pull/45))
  - default `new_permissions` to grant
  - strip deep-merged RocksDb `path` from shared store migrate JSON
  - clear emptyDir state contents instead of `rm` on the mount point
- complete v1Migrate answers and clear state dir safely



## [1.0.1] - 2026-10-29

### Fixed
- grant `statefulsets/scale` on the hooks Role so migrate prepare can scale the mail StatefulSet to 0 ([#44](https://github.com/kgrubb/stalwart-helm-chart/pull/44))
- allow migrate hooks to scale StatefulSets



## [1.0.0] - 2026-10-29

### Changed
- release 1.0.0 for breaking v1Migrate cutover ([#43](https://github.com/kgrubb/stalwart-helm-chart/pull/43))
  - prior merge used `feat!(chart):`, which the bump script does not treat as breaking, so it shipped 0.9.7
  - this uses `feat(chart)!:` so release bumps to 1.0.0
- bump major for refuse-closed v1Migrate cutover



## [0.9.7] - 2026-10-29

### Changed
- Chart update



## [0.9.6] - 2026-10-29

### Fixed
- seamless Stalwart 1.0 cutover via v1Migrate ([#41](https://github.com/kgrubb/stalwart-helm-chart/pull/41))
  - add `v1Migrate`: one helm upgrade scales mail to 0, runs `stalwart-migrate` into an empty target (`config`), then marks the release
  - refuse upgrades that would start 1.0 on a 0.16 store unless `v1Migrate` runs, `alreadyDone` is set, or the marker exists
  - apply `InMemoryStore` before `Coordinator`, fix OIDC bootstrap for 1.0, skip auto major image bumps
- keep v1Migrate upgrade-only so install cannot false-mark
- harden v1Migrate cutover against silent upgrades
- cut over 0.16 to 1.0 with a migrate Job



## [0.9.5] - 2026-10-27

### Changed
- Chart update



## [0.9.4] - 2026-10-24

### Changed
- keep HA upgrade guide LB/ingress agnostic
- add single-replica to HA upgrade guide

### Fixed
- bounce STS only when coordinator plan changes ([#40](https://github.com/kgrubb/stalwart-helm-chart/pull/40))
  - remove the `apply.rolloutRestart` footgun
  - after coordinator apply, hash the mounted plan file and compare to `stalwart.io/coordinator-plan-hash` on the StatefulSet (same idea as a config checksum annotation)
  - restart only when the plan is new or changed, then record the hash on the STS
  - CI asserts the skip path so a regression cannot silently bring back always-bounce
- bounce STS only when coordinator plan changes



## [0.9.3] - 2026-10-24

### Fixed
- gate apply STS bounce behind apply.rolloutRestart ([#39](https://github.com/kgrubb/stalwart-helm-chart/pull/39))
  - post-upgrade apply was always running `kubectl rollout restart`, so chart bumps bounced both mail pods even when the coordinator plan was a no-op
  - add `apply.rolloutRestart` (default `true` for first HA cutover). set `false` once coordination is live so upgrades stay online
- gate apply STS bounce behind apply.rolloutRestart



## [0.9.2] - 2026-10-24

### Fixed
- slim hook security helper and current kubectl image ([#38](https://github.com/kgrubb/stalwart-helm-chart/pull/38))
  - swap default `apply.kubectlImage` to `alpine/kubectl:1.37.1` (shell + current kubectl) instead of dead `bitnami/kubectl:1.32.3`
  - put hook `securityContext` back through `stalwart.hooks.containerSecurity` with `gid` / `noDrop`, so we stop pasting the same block five times
  - drop the narrating comments from #37. keep one note on the separate migrate-prepare Job and one on `noDrop`
- slim hook security helper and current kubectl image



## [0.9.1] - 2026-10-24

### Fixed
- make migrate/apply hooks runnable ([#37](https://github.com/kgrubb/stalwart-helm-chart/pull/37))
  - default `apply.kubectlImage` to `bitnami/kubectl:1.32.3` (shell required)
  - migrate prepare is a separate pre-upgrade Job so RWO PVC attach cannot block scale-down
  - apply/migrate containers no longer run the CLI as nobody with drop-all (was EPERM)
- make migrate/apply hooks runnable



## [0.9.0] - 2026-10-23

### Added
- optional Valkey dependency ([#36](https://github.com/kgrubb/stalwart-helm-chart/pull/36))
  - optional official Valkey chart dependency (`valkey.enabled`, oci://ghcr.io/valkey-io/valkey-helm)
  - empty `coordinator` + valkey enabled wires apply to the Valkey Service over redis (honors name/port overrides)
  - `valkey.auth.enabled` without an explicit `coordinator` url fails closed
- optional Valkey dependency for coordination

### Fixed
- wire Valkey port and fail closed on auth
- honor Valkey name overrides and build deps on release



## [0.8.1] - 2026-10-19

### Fixed
- bump Stalwart app image to v0.16.27



## [0.8.0] - 2026-10-15

### Added
- flip-values clustering (apply + opt-in migrate) ([#31](https://github.com/kgrubb/stalwart-helm-chart/pull/31))
  - Clustering knobs: `envFrom`, affinity, topology spread, PDB, ServiceMonitor.
  - When `coordinator` is set: wait for ready, `stalwart-cli apply`, roll StatefulSet (single-upgrade greenfield with `replicaCount >= 2`).
  - Opt-in `migration.enabled` + `migration.dataClaim` one-shot pre-upgrade Job for RocksDB → shared store.
  - Pinned `stalwartlabs/cli:1.0.13`. Fail-closed when `replicaCount > 1` without shared store / coordinator / recovery admin.
- flip-values clustering via apply and opt-in migrate

### Changed
- wait for ready with curl instead of python

### Fixed
- migrate wait selects server pods only



## [0.7.22] - 2026-10-12

### Changed
- Removes the temporary `copy-gpg-secret.yml` workflow after a successful copy to `kgrubb/nostalgiatv-helm-chart` ([#35](https://github.com/kgrubb/stalwart-helm-chart/pull/35))
- remove one-shot GPG copy workflow

### Fixed
- bump Stalwart app image to v0.16.26
- bump Stalwart app image to v0.16.25



## [0.7.21] - 2026-10-06

### Changed
- Removes the temporary `copy-gpg-secret.yml` workflow after a successful copy to `kgrubb/nostalgiatv-helm-chart` ([#35](https://github.com/kgrubb/stalwart-helm-chart/pull/35))
- remove one-shot GPG copy workflow

### Fixed
- bump Stalwart app image to v0.16.25



## [0.7.20] - 2026-09-28

### Fixed
- bump Stalwart app image to v0.16.24



## [0.7.19] - 2026-09-22

### Fixed
- bump Stalwart app image to v0.16.23



## [0.7.18] - 2026-09-14

### Fixed
- bump Stalwart app image to v0.16.22



## [0.7.17] - 2026-09-07

### Fixed
- bump Stalwart app image to v0.16.21



## [0.7.16] - 2026-08-31

### Fixed
- bump Stalwart app image to v0.16.20



## [0.7.15] - 2026-08-25

### Fixed
- bump Stalwart app image to v0.16.19



## [0.7.14] - 2026-08-18

### Fixed
- bump Stalwart app image to v0.16.18



## [0.7.13] - 2026-08-11

### Fixed
- bump Stalwart app image to v0.16.17



## [0.7.12] - 2026-08-03

### Fixed
- bump Stalwart app image to v0.16.16



## [0.7.11] - 2026-07-28

### Fixed
- bump Stalwart app image to v0.16.15



## [0.7.10] - 2026-07-21

### Fixed
- bump Stalwart app image to v0.16.14



## [0.7.9] - 2026-07-13

### Fixed
- bump Stalwart app image to v0.16.13



## [0.7.8] - 2026-07-07

### Fixed
- harden changelog generation and CI upgrade commit messages ([#33](https://github.com/kgrubb/stalwart-helm-chart/pull/33))
  - Fix changelog generation to recognize scoped conventional commits (`fix(ci):`, `fix(image):`), `Add`-style PR titles, and direct main commits that have no linked PR number.
  - Backfill `CHANGELOG.md` entries for chart releases `0.7.3` through `0.7.7` (GitHub release bodies were already updated separately).
  - Standardize the Upgrade Stalwart workflow on scoped conventional commit subjects such as `fix(image): bump Stalwart app image to vX.Y.Z` so future automated releases produce clean changelog lines without falling back to "Chart update".



## [0.7.7] - 2026-07-07

### Added
- Add mailService.externalTrafficPolicy for MetalLB L2 ([#32](https://github.com/kgrubb/stalwart-helm-chart/pull/32))
  - Adds optional `mailService.externalTrafficPolicy` to the mail LoadBalancer Service template.
  - Some networks hit TLS handshake resets, for example on `192.168.1.7:993`, when MetalLB announces the IP on a node without a working kube-proxy path to the Stalwart pod; `Local` keeps L2 ARP on the node running the mail pod.



## [0.7.6] - 2026-07-07

### Fixed
- bump Stalwart to v0.16.12



## [0.7.5] - 2026-07-01

### Fixed
- require component=server on mail Service selectors.



## [0.7.4] - 2026-07-01

### Fixed
- keep bootstrap hook Job out of mail Service endpoints.



## [0.7.3] - 2026-06-30

### Fixed
- dispatch release after Stalwart auto-upgrade ([#30](https://github.com/kgrubb/stalwart-helm-chart/pull/30))
  - Dispatch `release.yml` after the upgrade workflow pushes a Stalwart bump (`workflow_dispatch` works with `GITHUB_TOKEN`; `push` does not).
  - Teach Release to handle `workflow_dispatch` by diffing from the last `stalwart-*` tag.
- bump Stalwart to v0.16.11



## [0.7.2] - 2026-06-29

### Fixed
- mailService migration and tls-sync startup ([#29](https://github.com/kgrubb/stalwart-helm-chart/pull/29))
  - **tls-sync**: poll every 10s while cert-manager TLS files are missing or JMAP is unreachable, instead of sleeping for the full `reloadIntervalSeconds`. Fixes implicit-TLS SMTP/IMAP listeners accepting TCP but resetting TLS handshakes until the next slow poll cycle after pod restarts.
  - **mailService.name**: optional Service name override (e.g. `stalwart-mail`) so GitOps migrations can drop a hand-maintained LoadBalancer manifest and let Helm manage the same Service name + MetalLB IP without creating a second `*-mail` Service.
  - **startupProbe**: give Stalwart up to ~5 minutes on RocksDB recovery before liveness/readiness failures during restarts.



### Fixed
- **mailTls tls-sync**: poll every 10s while cert-manager files are missing or JMAP is unreachable, instead of sleeping for the full reload interval. Prevents implicit-TLS mail listeners from staying broken after pod restarts.
- **mailService**: optional `mailService.name` for adopting a hand-maintained LoadBalancer Service name during GitOps migration.
- **probes**: add a `startupProbe` so slow RocksDB recovery on restart does not trip liveness before the management listener is ready.

## [0.7.1] - 2026-06-29

### Fixed
- set GH_TOKEN for upgrade-stalwart workflow ([#28](https://github.com/kgrubb/stalwart-helm-chart/pull/28))
  - Fixes the Upgrade Stalwart workflow failing with exit code 4
  - Adds `GH_TOKEN: ${{ github.token }}` to the upgrade step so `gh api` can fetch the latest Stalwart release



## [0.7.0] - 2026-06-28

### Added
- optional mailService LoadBalancer for L4 mail ports ([#27](https://github.com/kgrubb/stalwart-helm-chart/pull/27))
  - Add `mailService` values block to expose SMTP/IMAP/POP3/Sieve on a dedicated LoadBalancer Service.
  - Keeps the main `service` ClusterIP for ingress to the management listener (Traefik + cert-manager pattern).



### Added
- Optional `mailService` LoadBalancer for L4 mail ports while the main Service stays ClusterIP for ingress.

## [0.6.2] - 2026-06-28

### Fixed
- use exec probes for management health checks ([#26](https://github.com/kgrubb/stalwart-helm-chart/pull/26))
  - Replace kubelet `httpGet` liveness/readiness probes with `exec` probes that `curl` the management health endpoints on `127.0.0.1`.
  - On k3s/Flannel, probes from the node bridge to the pod IP can fail with connection reset/EOF while Stalwart is healthy, causing CrashLoopBackOff.



### Fixed
- Use exec probes against the management listener on localhost. On some CNIs (e.g. k3s/Flannel), kubelet `httpGet` checks to the pod IP can fail with connection reset while Stalwart is healthy.

## [0.6.1] - 2026-06-28

### Changed
- auto-sync Stalwart releases ([#25](https://github.com/kgrubb/stalwart-helm-chart/pull/25))
  - Add a daily workflow that checks [Stalwart releases](https://github.com/stalwartlabs/stalwart/releases) and bumps `image.tag` and `appVersion` when a newer version is published.
  - Map upstream semver to conventional commit prefixes (`fix:` patch, `feat:` minor, `feat!:` major) so the existing release workflow publishes the chart.
  - Document automatic release syncing in the README.



## [0.6.0] - 2026-06-26

### Changed
- Chart update



## [0.5.3] - 2026-06-26

### Changed
- Chart update



## [0.5.2] - 2026-06-26

### Changed
- Chart update



## [0.5.1] - 2026-06-26

### Changed
- Chart update



## [0.5.0] - 2026-06-26

### Changed
- Chart update



## [0.4.1] - 2026-06-26

### Changed
- Chart update



## [0.4.0] - 2026-06-26

### Added
- add recovery admin existingSecret and OIDC bootstrap ([#24](https://github.com/kgrubb/stalwart-helm-chart/pull/24))



## [0.3.0] - 2026-06-21

### Added
- bump Stalwart to v0.16.10 ([#23](https://github.com/kgrubb/stalwart-helm-chart/pull/23))
  - Update the Stalwart image from v0.16.8 to the latest release, v0.16.10.
  - Bumps both image.tag (values.yaml) and appVersion (Chart.yaml).



## [0.2.9] - 2026-06-21

### Changed
- satisfy kube-linter and yamllint ([#22](https://github.com/kgrubb/stalwart-helm-chart/pull/22))
  - Harden the default pod/container securityContext so the kube-linter security checks pass for real: runAsNonRoot, allowPrivilegeEscalation: false, drop all capabilities (keeping NET_BIND_SERVICE for the privileged mail ports), and RuntimeDefault seccomp.
  - Suppress the dangling-service false positive on both Services via a scoped ignore-check.kube-linter.io annotation -- the backing StatefulSet is invisible to kube-linter when deployed through a HelmChart CRD.
  - Add .kube-linter.yaml excluding only deployment-specific checks (unset-cpu/memory-requirements, no-read-only-root-filesystem).
  - Add .yamllint that ignores Helm templates, allows the GitHub Actions on: key, disables document-start, and sets line length to 120.



## [0.2.8] - 2026-06-13

### Fixed
- generate changelog from squash-merged PR commits ([#21](https://github.com/kgrubb/stalwart-helm-chart/pull/21))
  - Read PR numbers from squash commit subjects instead of merge commits
  - Skip chore(release) bot commits
  - Map chore, docs, and ci prefixes to Changed



## [0.2.7] - 2026-06-13

### Changed
- Chart update



## [0.2.5] - 2026-06-13

### Changed
- Chart update



## [0.2.4] - 2026-06-13

### Changed
- Chart update



## [0.2.3] - 2026-06-13

### Changed
- Chart update



## [0.2.1] - 2026-06-13

### Changed
- Chart update



## [0.2.0] - 2026-06-13

### Added
- generate Keep a Changelog release notes from merged PRs ([#4](https://github.com/kgrubb/stalwart-helm-chart/pull/4))
  - Generates Keep a Changelog release notes from merged PR `## Summary` bullets, categorized by conventional PR titles
  - Writes `charts/stalwart/RELEASE-NOTES.md` for chart-releaser and prepends each release to `CHANGELOG.md`



## [0.1.1] - 2026-06-13

### Fixed
- Harden chart templates and simplify release automation ([#1](https://github.com/kgrubb/stalwart-helm-chart/pull/1))
  - Fixes invalid empty `Secret`/`envFrom` rendering when `recoveryAdmin` is disabled
  - Simplifies release workflow to a single bump → chart-releaser → commit path
  - Publishes chart packages on `gh-pages` via `packages-with-index: true`
  - Adds a `CI` workflow for `helm lint --strict` and template rendering
  - Trims docs/values defaults (`recoveryAdmin.enabled: false`, no placeholder password in git)

## [0.1.0] - 2026-06-13

### Added
- Initial Stalwart Helm chart
