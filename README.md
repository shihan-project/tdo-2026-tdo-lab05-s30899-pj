# TDO lab05: od commita do działającej aplikacji w Kubernetesie

Treść zadań dostajesz na zajęciach. Dostęp do klastra (VPN, kubeconfig, Headlamp) masz w osobnym pliku od prowadzącego.

## Co tu jest

| Katalog | Zawartość |
|---|---|
| `backend/` | serwer w Pythonie, port 8080 |
| `frontend/` | strona + Nginx, port 8080 |
| `k8s/` | tu napiszesz manifesty |
| `.github/workflows/` | build i push dwóch obrazów do GHCR |

## Przed startem

1. **Settings → Secrets and variables → Actions → Variables**: `K3S_NAMESPACE` = Twój indeks (np. `s12345`), a od zadania 2 także `CI_RUNNER` = `tdo-arc`.
2. **Settings → Environments**: utwórz `lab`.

## Aplikacja

| Adres | Odpowiedź |
|---|---|
| frontend `/` | strona z SHA frontendu i odpowiedzią backendu |
| frontend `/revision.txt` | SHA frontendu |
| frontend `/api/version` | odpowiedź backendu (Nginx woła Service `backend`) |
| backend `/version` | `{"component": "backend", "git_sha": "…", "hostname": "…"}` |
| `/healthz`, `/readyz` | sondy obu komponentów |

Do ćwiczeń z sondami: `STARTUP_DELAY_SECONDS` opóźnia start backendu, a pliki `/tmp/fail-readyz` i `/tmp/fail-healthz` w kontenerze psują odpowiednią sondę.
