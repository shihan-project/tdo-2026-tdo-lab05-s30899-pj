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

---

# Rozwiązanie

Zadania wykonane na macOS. Klaster jest dostępny tylko przez VPN uczelni, więc najpierw instalator tras z BSS i połączenie VPN „PJATK”. Aplikację sprawdzałem przez `kubectl proxy` na porcie 8001, Headlamp przez `port-forward` na 8081. Odczyty są w [`raport.md`](raport.md), serie z bloku 04 w `pomiary/`.

Przygotowanie środowiska:

```bash
brew install watch
curl -fsSL https://bss.pja.edu.pl/installers/pjatk-vpn-routes.sh | sudo bash
export NS=s00000
export KUBECONFIG="$HOME/Downloads/${NS}.kubeconfig"
chmod 600 "$KUBECONFIG"
kubectl -n tdo-headlamp port-forward service/headlamp 8081:80
kubectl proxy --port=8001
obraz_yaml() { kubectl set image --local -f "k8s/$1-deployment.yaml" "$1=$2" -o yaml; }
```

Sprzątanie (aplikacja zostaje w klastrze):

```bash
docker logout ghcr.io
sudo rm /etc/ppp/ip-up
brew uninstall watch && brew autoremove
```

| Zadanie | Polecenie | Oczekiwany wynik | Wynik |
|---|---|---|---|
| 1 | run CI na `ubuntu-latest` | SHA w obu obrazach | run 47630898816 |
| 2 | `CI_RUNNER=tdo-arc` | buildy na `tdo-arc` | run 49585502301 |
| 3 | log buildu | dwa digesty | `BACK_A`, `FRONT_A` |
| 4 | `docker pull` po `docker logout` | pull bez logowania | ok |
| 5 | `kubectl -n arc-runners get pods -o wide --watch` | pusta pula | brak podów |
| 6 | workflow Obserwacja runnera | ten sam pod w logu i CLI | `tdo-arc-runner-4v27k` |
| 7 | `get pod "$RUN_POD"`, Headlamp | ten sam pod w obu | Running, Ready True |
| 8 | `wait --for=delete "pod/$RUN_POD"` | pod usunięty | condition met |
| 9 | `obraz_yaml backend "$BACK_A" \| kubectl apply -f -` | rollout OK | 0 restartów |
| 10 | `curl …/backend:http/proxy/version` | 200, SHA_A | ok |
| 11 | `curl …/frontend:http/proxy/revision.txt`, `/api/version` | dwa SHA | oba SHA_A |
| 12 | `touch /tmp/fail-readyz`, `/tmp/fail-healthz` | readiness bez restartu, liveness z restartem | ok |
| 13 | push zmiany w HTML | SHA_B ≠ SHA_A | run 50597435644 |
| 14 | `probkuj \| tee rolling.log` | bez błędów | 80× 200 |
| 15 | `probkuj \| tee recreate.log` | przerwa przy Recreate | 55× 200, 25× 502 |
| 16 | apply A, RollingUpdate | SHA_A | ok |
| 17 | `read-pods.yml` | lista podów | run 50598406063 |
| 18 | job `deploy` z OIDC | `can-i` yes / no | ok |
| 19 | `set image --local … \| kubectl apply -f -` | oba rollouty OK | run 50598766205 |
| 20 | push zmiany aplikacji | 3× SHA pushu | run 50599057703 |
