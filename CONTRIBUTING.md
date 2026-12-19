# Contributing

Contributions are welcome.

## Bug reports and feature requests

Open a [GitHub Issue](https://github.com/Airat71/monitoring-stack/issues).

## Pull requests

- For small fixes (docs, typos, config corrections) — open a PR directly.
- For larger changes (new dashboards, new Ansible roles, new alert rules) — open an Issue first to discuss.
- A new or changed alert rule comes with a case in `prometheus-grafana/alerts_test.yml`: one where it fires and, if the rule filters anything out, one where it must stay quiet.

## What's in scope

- Grafana dashboards
- Prometheus alert rules
- Ansible roles and playbooks
- Documentation improvements
- Bug fixes

## Code style

- YAML: 2-space indentation
- Shell scripts: pass ShellCheck (CI enforces this)
- Ansible: idempotent tasks, no hardcoded IPs or passwords

## CI pipeline

Every pull request runs independent workflows:

| Workflow | File | Triggers | Purpose |
|----------|------|----------|---------|
| **Security** | `security.yml` | all pushes + PRs | TruffleHog full-history secrets scan |
| **CI** | `ci.yml` | pushes/PRs (skips docs-only) | Docker Compose validation, Prometheus config, alert rule tests, YAML lint, ShellCheck |
| **Smoke test** | `smoke-test.yml` | PRs/pushes that touch the stack, Ansible, dashboards or the check scripts; weekly; manual | Starts the stack with Docker Compose and with the Ansible playbook, checks that Prometheus, Alertmanager and Grafana answer and every scrape target is up, and that a second playbook run changes nothing. A separate job starts the latest release with data, upgrades to the commit under test on the same volumes and checks that the smoke check passes and that the Grafana folder, Prometheus data and all dashboards survive (`scripts/upgrade-check.sh`) |

The security scan has no `paths-ignore` — it runs on every change without exception.

The smoke test runs on `ubuntu-24.04` only. It does not replace the manual check on other Ubuntu versions and ansible-core releases listed in the README.

**To pass CI locally before pushing:**

```bash
# Validate Docker Compose config
GRAFANA_PASSWORD=local-check docker compose -f prometheus-grafana/docker-compose.yml config -q

# Validate Prometheus config and alert rules
docker run --rm --entrypoint promtool \
  -v "$(pwd)/prometheus-grafana/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
  -v "$(pwd)/prometheus-grafana/alerts.yml:/etc/prometheus/alerts.yml:ro" \
  prom/prometheus:v3.14.0 \
  check config /etc/prometheus/prometheus.yml

# Test alert rules (prometheus-grafana/alerts_test.yml)
docker run --rm --entrypoint promtool \
  -v "$(pwd)/prometheus-grafana:/rules:ro" -w /rules \
  prom/prometheus:v3.14.0 \
  test rules alerts_test.yml

# YAML syntax, same check as CI (needs PyYAML: python3 -m pip install pyyaml)
python3 - <<'PY'
import yaml
from pathlib import Path
skip = {".git", ".github", "grafana-dashboards"}
for p in [*Path(".").rglob("*.yml"), *Path(".").rglob("*.yaml")]:
    if not skip & set(p.parts):
        yaml.safe_load(p.read_text())
print("YAML OK")
PY

# ShellCheck (brew install shellcheck, or apt install shellcheck)
shellcheck --severity=warning scripts/*.sh
```

All contributions are licensed under [MIT](LICENSE.md).
