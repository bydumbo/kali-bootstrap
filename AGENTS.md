# AGENTS.md – kali-bootstrap

Richtet auf Kali-Linux-Geräten einen Datei-Sync von `$HOME` über ein privates GitHub-Repo `kali-sync` ein
(Bare-Repo `~/.kali-sync`, Work-Tree `$HOME`, gerätegebundener Deploy Key, Whitelist, `systemd`-User-Timer).
Nutzerdoku: `README.md`.

## Aufbau

| Datei | Zweck |
| --- | --- |
| `setup.sh` | Idempotentes Setup/Update eines Geräts (config.env, Deploy Key, Bare-Repo, Hook, Shell, systemd) |
| `uninstall.sh` | Entfernt Timer, Units, `~/.local/bin/kali-sync` und die `# BEGIN kali-sync`-Blöcke; Nutzerdaten bleiben |
| `bin/kali-sync` | CLI `sync`, `now`, `status`, `log`, `add <pfad>` (wird nach `~/.local/bin` kopiert) |
| `hooks/pre-commit` | Blockt große Dateien (`MAX_FILE_MB`), Secret-Dateinamen, private Schlüssel, Gitlinks |
| `systemd/`, `templates/` | Timer/Service-Units, Whitelist-`.gitignore`, gepinnte GitHub-Hostkeys |

## Regeln

- Reines Bash: `#!/usr/bin/env bash`, `set -euo pipefail`, LF-Zeilenenden (`.gitattributes`), keine neuen Abhängigkeiten.
- Nutzertexte, Fehlermeldungen und `usage()` auf Deutsch; bestehende Formulierungen und Exit-Codes beibehalten.
- `setup.sh`, `uninstall.sh` und `bin/kali-sync` verändern `$HOME`, `~/.ssh`, `~/.zshrc` und systemd: nie gegen ein
  echtes Home ausführen, nur mit `HOME="$(mktemp -d)"` und ohne Netzwerkzugriff.
- Sicherheitsinvarianten nicht abschwächen: Whitelist statt Blacklist, Secret-Prüfungen im `pre-commit`-Hook,
  Konflikte nie automatisch auflösen, nie ohne erfolgreichen Pull pushen, gepinnte Hostkeys.
- Keine Secrets, Hostnamen oder Nutzernamen ins Repo (öffentliches Repository). `config.env` bleibt ignoriert.
- Änderungen an CLI-Befehlen auch in `usage()` und in der Befehlstabelle in `README.md` nachziehen.

```agent-harness
test: for f in setup.sh uninstall.sh bin/kali-sync hooks/pre-commit; do bash -n "$f" || exit 1; done && HOME="$(mktemp -d)" bash bin/kali-sync --help >/dev/null
```
