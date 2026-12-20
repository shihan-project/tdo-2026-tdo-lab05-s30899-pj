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

Zadania wykonane na macOS (Apple Silicon). Klaster jest osiągalny tylko przez VPN uczelni (L2TP „PJATK”); trasy do sieci klastra dodaje hook `/etc/ppp/ip-up` z instalatora BSS. Kubeconfig stanowiska leży poza repozytorium (`~/Downloads/<indeks>.kubeconfig`). Aplikację oglądam wyłącznie przez `kubectl proxy` na `127.0.0.1:8001`, Headlamp przez `port-forward` na `127.0.0.1:8081`. Pełne odczyty są w [`raport.md`](raport.md).

Przygotowanie środowiska:

```bash
brew install watch
curl -fsSL https://bss.pja.edu.pl/installers/pjatk-vpn-routes.sh | sudo bash   # potem połączyć VPN „PJATK”
export NS=s00000
export KUBECONFIG="$HOME/Downloads/${NS}.kubeconfig"
chmod 600 "$KUBECONFIG"
kubectl auth whoami
kubectl -n tdo-headlamp port-forward service/headlamp 8081:80   # osobny terminal
kubectl proxy --port=8001                                       # osobny terminal
# obraz wstawiany do manifestu przed apply:
obraz_yaml() { kubectl set image --local -f "k8s/$1-deployment.yaml" "$1=$2" -o yaml; }
```

Repozytorium: zmienne Actions `K3S_NAMESPACE` i `CI_RUNNER=tdo-arc`, środowisko `lab`. Sekret `K3S_READ_TOKEN` był tylko na czas zadania 17.

Sprzątanie (aplikacja zostaje w klastrze do odbioru):

```bash
# Ctrl+C: kubectl proxy, port-forward Headlamp, watche; wylogowanie z Headlamp
docker logout ghcr.io
sudo rm /etc/ppp/ip-up                       # i rozłączenie VPN
rm ~/Downloads/${NS}.kubeconfig              # po odbiorze, dostęp i tak wygasa
brew uninstall watch && brew autoremove
```

| Zadanie | Polecenie | Oczekiwany wynik | Wynik |
|---|---|---|---|
| 1 | run CI na `ubuntu-latest` | SHA trafia do obrazów | run 47630898816, `GIT_SHA` → `/app/REVISION` i `/site/revision.txt` |
| 2 | `CI_RUNNER=tdo-arc`, CI → Run workflow | buildy na `tdo-arc`, ten sam SHA | run 49585502301, `tdo-arc-runner-wqs4h` i `-k7w7q` |
| 3 | odczyt `pushing manifest` z logu | dwa digesty `ghcr.io/…@sha256:…` | `BACK_A`/`FRONT_A` z runu 49585502301, `packages: write` przez `GITHUB_TOKEN` |
| 4 | `docker logout ghcr.io`, `docker pull` po digestach | pull bez poświadczeń | oba pobrane, `REVISION` = SHA_A |
| 5 | `kubectl -n arc-runners get pods -o wide --watch` | pusta pula przed startem | `No resources found`, Headlamp pusty |
| 6 | Obserwacja runnera → `RUNNER_NAME`/`POD_NAME` | ta sama nazwa w logu i CLI | run 50596903630, `tdo-arc-runner-4v27k`, Queued 16 s, Pending ok. 7 s |
| 7 | `get pod "$RUN_POD"` (węzeł, faza, Ready) | ten sam pod w CLI i Headlamp | run 50599954221, `tdo-arc-runner-8422c`: ten sam węzeł, `Running`, `Ready=True` w obu |
| 8 | `wait --for=delete "pod/$RUN_POD"` | pod usunięty po jobie | `condition met`, `--ignore-not-found` pusty |
| 9 | `obraz_yaml backend "$BACK_A" \| kubectl apply -f -` | rollout OK, start bez restartu | start ok. 23 s, `restartCount=0` |
| 10 | `curl …/services/backend:http/proxy/version` | 200, SHA_A | 200, `component=backend`, SHA_A |
| 11 | `curl …/frontend:http/proxy/revision.txt` i `/api/version` | dwa SHA pod jednym adresem | oba SHA_A |
| 12 | `exec … touch /tmp/fail-readyz`, potem `fail-healthz` | readiness bez restartu, liveness z restartem | 0/1 i 502 bez restartu; `Killing`, `restartCount=1`, ten sam UID |
| 13 | push zmiany HTML, `describe resourcequota` | SHA_B ≠ SHA_A, miejsce na surge | run 50597435644, 250m/300m CPU |
| 14 | `probkuj \| tee rolling.log` + apply B | brak błędów, nakładanie A/B | 80× 200 (33 A, 47 B), oba pody przez 12 s |
| 15 | `strategy: {type: Recreate}`, `probkuj \| tee recreate.log` | przerwa bez backendu | 55× 200, 25× 502, 0× 000 |
| 16 | `obraz_yaml … "$BACK_A"/"$FRONT_A"`, RollingUpdate | digesty A, HTTP SHA_A | oba SHA_A, strategia RollingUpdate |
| 17 | workflow `read-pods.yml` z `K3S_READ_TOKEN` | lista własnych podów | run 50598406063, 2 pody jak na laptopie |
| 18 | job `deploy` z OIDC, `auth whoami`, `can-i` | tożsamość workflow, yes/no | `tdo:github:<repo>`, yes / no w `kube-system` |
| 19 | `set image --local … \| kubectl apply -f -`, `rollout status` | obrazy = wyjścia buildów | run 50598766205, oba rollouty OK |
| 20 | push zmiany aplikacji, odczyt przez proxy | 3× SHA = SHA pushu | run 50599057703, 3× `f8a0985…` |
