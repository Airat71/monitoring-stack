# Changelog

All notable changes to this project are documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions follow [Semantic Versioning](https://semver.org/).

---

## [Unreleased]

### Added
- `prometheus-grafana/alerts_test.yml`: `promtool` unit tests for all 17 alert rules, run by CI. Each rule has a case where it fires. The rules that filter something out also have a case where they must stay quiet (a short blip for `InstanceDown`, `/data` for `DiskSpaceLow`, `squashfs` for `FilesystemReadonly`, a job outside the core list for `ServiceDown`, no exporter at all for the three optional-exporter rules). Before this, CI only checked that the rule files parse. Checked by breaking each rule in a copy (a threshold, a filter, a `for:`): the tests fail every time.

## [2.3.2] - 2026-11-17

### Fixed
- Upgrading from v2.2.0 over an existing Grafana volume now applies the `nginx`, `postgresql` and `redis` dashboards. Their files kept the same path but got new uids in v2.3.0. Grafana 13.2.3 does not save a file in that case (`failed to save dashboard` in its log) while `docker compose up -d` exits 0. The dashboards are now provisioned from `/etc/grafana/provisioning/dashboards/monitoring-stack`. Checked on Docker Compose and, in CI, with the Ansible playbook.
- The Ansible playbook restarts Grafana when the dashboard provider file changes. Grafana reads providers only at start, so without a restart an upgraded server kept the old provider and the old dashboards. The old `grafana/provisioning/dashboards/json` folder on the server is no longer used; the playbook leaves it, delete it if you like.

### Changed
- `disableDeletion` is now `false`: Grafana deletes provisioned dashboards whose file is gone, so old ones no longer pile up after an upgrade. Dashboards made in the UI are not touched. While the dashboards folder is empty or not mounted, Grafana removes the provisioned ones; they return when the files are back. If you already upgraded to v2.3.0 or v2.3.1, four old dashboards stay in Grafana; delete them by hand (see `docs/TROUBLESHOOTING.md`).
- `scripts/upgrade-check.sh` also checks that a dashboard made in the UI survives the upgrade and that nothing else is left over. The `upgrade` job of the smoke test starts from the latest release, v2.3.1, v2.3.0 and v2.2.0. A new job, `ansible-upgrade` (`scripts/ansible-upgrade-check.sh`), runs the playbook of v2.3.1, v2.3.0 or v2.2.0 and then the playbook of the new version over the same install.

## [2.3.1] - 2026-11-08

### Added
- `scripts/upgrade-check.sh` and an `upgrade` job in the smoke test: starts the latest release with data, upgrades to the commit under test on the same volumes, and checks that the smoke check passes, the Grafana folder and Prometheus data survive and every dashboard file is provisioned without errors. Found by running the v2.2.0 to v2.3.0 upgrade, which leaves three new dashboards unapplied (see `docs/TROUBLESHOOTING.md`).

### Changed
- Quick Start, README and Installation Guide: verify with `scripts/smoke-check.sh` instead of `docker compose ps`, list the ports that must be free, use either Option A or Option B on a host.
- `docs/UPGRADE.md`: upgrade steps for the Docker Compose path.
- `docs/TROUBLESHOOTING.md`: port conflicts, the Grafana password after the first start, dashboards after the v2.2.0 to v2.3.0 upgrade, Ansible on a host that already runs a stack or a Node Exporter.

## [2.3.0] - 2026-10-26

### Added
- Pull request template and issue templates (bug report, feature request) in `.github/`.
- Smoke test workflow (`smoke-test.yml`): starts the stack with Docker Compose and with the Ansible playbook on `ubuntu-24.04`, checks readiness, loaded alert rules and that all scrape targets are up, and runs the playbook a second time expecting `changed=0`. Runs on relevant PRs and pushes, weekly, and on demand. `scripts/smoke-check.sh` does the checks and can be run against any stack on loopback ports.
- Fail2ban dashboard expanded to 7 panels: sparklines on current bans and failed attempts, new "Attacks last 24 h" and "Total attacks blocked" panels.
- Alert `Fail2banSocketDown` when `f2b_up == 0`. The exporter process can stay up while the socket is unreachable, so a Prometheus `up` check does not cover this.

### Changed
- All dashboards filter by job name dynamically — no hardcoded job names. Works with any scrape job name in `prometheus.yml`.
- `HighLoadAverage` alert fixed: now correctly matches CPU count per instance.
- `Fail2banHighAttackRate` alert updated to use `f2b_jail_banned_total` metric (matches hctrdev exporter).
- `docs/FAIL2BAN_ENHANCED.md`: image `0.10.3` runs as uid 0. The guide mounts `/var/run/fail2ban` read-only, scrapes `fail2ban-exporter:9191` on the Compose network, and does not change socket permissions. A `RuntimeDirectoryPreserve=yes` drop-in keeps the directory across `systemctl restart fail2ban`; without it `f2b_up` stays 0 until the exporter container restarts.
- Dashboards are generated by `scripts/build-dashboards.py` — do not edit JSON files directly.

### Fixed
- `FilesystemReadonly` ignores `ramfs`. On Ubuntu 22.04 systemd mounts `/run/credentials/systemd-sysusers.service` as a read-only `ramfs`, so the alert went pending on a healthy host.
- Remote Node Exporter listens on the inventory IPv4 address so Prometheus can scrape it. The monitoring server still publishes `127.0.0.1:9100`.
- The systemd unit no longer uses `/host/proc`. The Docker install on extra hosts passes `--path.rootfs=/rootfs`.
- The first Ansible run fills an empty `GRAFANA_PASSWORD` and reloads Prometheus. It does not recreate the whole stack on every run.
- Node Exporter on extra hosts accepts TCP 9100 only from the monitoring server. The container drops all capabilities. Alertmanager config is checked with `amtool`, and a Telegram token is not printed in the play recap.
- Prometheus config rendered invalid YAML when `monitored_nodes` was not empty. Targets now use `node_exporter_bind_ip` (default `ansible_host`).
- `node_exporter_install_method` set in the inventory now takes effect. A play variable used to override it.
- Prometheus, Alertmanager and Blackbox restart when their config files change. The files are single-file bind mounts, and a replaced file stayed invisible to the container after a reload. The playbook then waits for `/-/ready`.
- systemd install of Node Exporter: sha256 is pinned for x86_64 and aarch64, the archive is unpacked into a root-owned directory under the install dir instead of `/tmp`, and the service restarts when the binary changes.
- The Node Exporter firewall allows requests from the host itself. The controller-side dashboard check no longer needs `sudo`.
- `scripts/backup-monitoring.sh` runs with `umask 077`, so archives and the config copy are owner-only. It now also copies `blackbox.yml` and `.env`, and no longer hides `cp` errors.

### Removed
- `docs/PRODUCTION_CHECKLIST.md` — content merged into SECURITY.md and OPERATIONS.md.

---

## [2.2.0] - 2026-10-04

### Fixed
- `docker compose up` starts the full stack correctly: Prometheus, Grafana, Alertmanager, Node Exporter, and Blackbox on port 3001.
- Alertmanager works without a Telegram token configured.
- Provisioned dashboards connect to Prometheus automatically on first start.

### Security
- Stack refuses to start without `GRAFANA_PASSWORD`. No default password.
- All image tags pinned to stable releases.
- Dashboard edits from the Grafana UI are disabled; `grafana-dashboards/json/` is the only source of truth.

---

## [2.1.0] - 2026-10-02

### Added
- TruffleHog secrets scan on every push and PR — runs unconditionally, cannot be skipped by path filters.
- Automatic GitHub Release on `v*.*.*` tags.
- Dependabot: weekly updates for GitHub Actions.

### Changed
- CI split into `security.yml` (secrets scan) and `ci.yml` (linting and validation).
- README dashboard table includes source links and license attribution.

---

## [2.0.0] - 2026-09-30

### Added
- `ansible/` — Ansible playbook and roles for one-command deployment.
- `grafana-dashboards/json/` — 7 pre-built dashboard JSON files, provisioned automatically.
- `alerts/alertmanager.example.yml` — alert routing configuration template.
- `scripts/backup-monitoring.sh` — automated backup script with optional cron setup.
- `scripts/fetch-dashboards.sh` — dashboard management script.
- `fail2ban/` — fail2ban integration guide and configuration.
- 20 documentation guides: ALERTMANAGER, BACKUP, BLACKBOX, DASHBOARD_IMPORT, DEPLOYMENT, FAIL2BAN_ENHANCED, GRAFANA_DASHBOARDS, MONITORING, MULTI_SERVER, NGINX_MONITORING, OPERATIONS, POSTGRESQL_MONITORING, QUICK_REFERENCE, RABBITMQ_MONITORING, REDIS_MONITORING, RUNBOOK, SECURITY, TROUBLESHOOTING, UPGRADE, INDEX.
- CI: YAML validation job for Ansible configs and alert rules; ShellCheck job for `scripts/`.
- CI: `concurrency` group with cancel-in-progress.

### Changed
- Full stack open-sourced: Ansible, dashboards, alert rules, and all documentation in one repository.
- README rewritten: community-first structure, Quick Start section, architecture diagram.
- INSTALLATION_GUIDE covers both Docker Compose and Ansible deployment paths.

### Removed
- Commercial documentation (PURCHASE, SERVICES, FEATURES comparison).

---

## [1.0.2] - 2026-01-18

### Added
- Dashboard screenshots.
- Multipass quick-demo script.

### Changed
- fail2ban monitoring: 5 jails configured, Prometheus exporter integrated.
- Grafana dashboards use automated provisioning — no manual import required.

---

## [1.0.1] - 2026-01-17

### Added
- Log rotation and disk management scripts.
- Health check automation.

---

## [1.0.0] - 2026-01-12

### Added
- Initial production stack: Prometheus, Grafana, Alertmanager via Docker Compose.
- fail2ban integration: 5 jails (sshd, nginx-http-auth, nginx-limit-req, nginx-botsearch, recidive) with Prometheus metrics exporter.
- Ansible playbook for multi-server deployment.
- Operations runbook and security guide.

### Security
- fail2ban Prometheus exporter exposes ban and failure counts per jail.
- Grafana binds to localhost only; access via SSH tunnel.

---

## [0.9.0] - 2026-01-11

### Added
- Ansible automation for full stack deployment.
- Automated Node Exporter installation on multiple servers.
- Idempotent playbooks.

---

## [0.8.0] - 2026-01-10

### Added
- Alertmanager with 13 alert rules.
- Telegram and email notification channels.
- Alert grouping and routing.

---

## [0.7.0] - 2025-12-29

### Added
- Backup automation scripts.
- DEPLOYMENT.md, BACKUP.md, QUICK_REFERENCE.md.

### Changed
- Docker Compose configuration optimised for production resource usage.

---

## [0.6.0] - 2025-12-15

### Added
- Grafana dashboard provisioning with automated datasource configuration.
- Basic alert rules.
- Node Exporter full dashboard.

---

## [0.5.0] - 2025-12-01

### Added
- Initial stack: Prometheus, Grafana, Node Exporter, Blackbox Exporter, Docker Compose setup.
