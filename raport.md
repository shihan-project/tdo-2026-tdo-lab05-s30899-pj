# ARC + K3s — raport od commita do HTTP

Data: 2026-12-19/20 (pomiary 2026-12-20, czasy w UTC) · repozytorium aplikacji (odnośnik dla prowadzącego): https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj

Wpisane wartości to własne odczyty z terminala i logów Actions. Namespace zapisano jako `s00000`, węzły jako `węzeł-A`/`węzeł-B`; adresy IP podów, adres API i tokeny pominięto.

## 01 · Dwa obrazy z jednego commita (20 min)

1. **Punkt odniesienia:** ID/link runu na `ubuntu-latest`: [47630898816](https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj/actions/runs/47630898816) (push „Initial commit”, joby `frontend / build` i `backend / build`, obraz runnera `ubuntu-26.04`) · SHA: `1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2` · gdzie w obu obrazach trafia `REVISION` i jak go odczyta HTTP: `build-image.yml:29` przekazuje `--build-arg "GIT_SHA=$GITHUB_SHA"`. Backend: `backend/Dockerfile:5–6` (`ARG GIT_SHA`, zapis do `/app/REVISION`), `app.py:13,37` czyta plik i zwraca go jako `git_sha` w `GET /version`. Frontend: `frontend/Dockerfile:4–6` zapisuje SHA do `/site/revision.txt`, Nginx serwuje go jako `GET /revision.txt`, a `index.html:13` wstawia go do strony przez SSI. Tag w rejestrze nie jest treścią strony; wersja strony i odpowiedź backendu to dwa osobne odczyty.
2. **Zmiana wykonawcy:** ustawienie wybierające `tdo-arc`: zmienna repozytorium `CI_RUNNER=tdo-arc`, czytana przez wspólne `runs-on: ${{ vars.CI_RUNNER || 'ubuntu-latest' }}` (`build-image.yml:15`, wywoływany przez oba joby `ci.yml`) · ID/link i SHA nowego runu: [49585502301](https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj/actions/runs/49585502301) (`workflow_dispatch`), SHA `1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2` · faktyczny wykonawca w obu jobach (krok „Set up job”): frontend `Runner name: 'tdo-arc-runner-wqs4h'`, backend `Runner name: 'tdo-arc-runner-k7w7q'`, oba `Runner group name: 'tdo-arc-classroom'` · czy porównujesz ten sam commit? Tak — zmiana zmiennej nie tworzy commita, run uruchomiono ręcznie na tym samym `main`. `tdo-arc` to etykieta puli, `tdo-arc-runner-…` to pojedynczy, efemeryczny runner.
3. **Publikacja:** joby publikujące: `frontend / build`, `backend / build` · sposób uwierzytelnienia i uprawnienie do GHCR (tylko nazwy): `permissions: {contents: read, packages: write}`; w logu „GITHUB_TOKEN Permissions”: Contents read, Metadata read, Packages write; `docker login ghcr.io -u "$GITHUB_ACTOR"` z efemerycznym `github.token` joba → `Login Succeeded`. Na ARC build idzie przez `BUILDKIT_HOST` (`docker buildx create --driver remote`). Ten sam commit zbudowany na `ubuntu-latest` dał inne digesty (backend `362fb562…`, frontend `9078bc54…`) — jako A przyjęto wynik runu na `tdo-arc`.
4. **Anonimowy pull:** widoczność obu pakietów: Public (sprawdzone w Packages) · wynik osobnego pobrania obu obrazów po digestach bez poświadczeń: po `docker logout ghcr.io` oba `docker pull --platform linux/amd64 "$BACK_A"` / `"$FRONT_A"` → `Status: Downloaded newer image`, digest zgodny z runem; dodatkowo `/app/REVISION` i `/site/revision.txt` w pobranych obrazach = `SHA_A`; kopie lokalne usunięte · dlaczego sam stan `Running` nie jest dowodem? Węzeł mógł mieć obraz w pamięci podręcznej albo pobrać go innym kanałem; o anonimowym dostępie świadczy dopiero pull bez poświadczeń. W klastrze nie ma `imagePullSecrets`.

| Wydanie | Pełny SHA commita | Run publikacji | Pełny `ghcr.io/…@sha256:…` backendu | Pełny `ghcr.io/…@sha256:…` frontendu |
|---|---|---|---|---|
| A (własne, run na `tdo-arc`) | `1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2` | 49585502301 | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-backend@sha256:b8eeaf3f9b6efa145cdc708fb388884259e1b147f192217e4ceb1516db3c69b7` | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-frontend@sha256:97fc5e57e87efaa1ab94d12b969ddffe7bb180f24af83d0c286485d8121475af` |
| B (inny commit) | `21e2ba5da96ecb2ebcaf41b44b0d4294b7396d47` | 50597435644 | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-backend@sha256:ceea4ffd5bc748ec0f34aaa889dbf327f8a0f736d67320c36ca2deb0e0ebe8de` | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-frontend@sha256:1d4ca7478db8ba929276e5ae5993a0b4bcf1d9c3631f2b4d3f1db5aefaab673f` |
| C (ostatni push i OIDC) | `f8a0985dcca83783556d281aec628840a993c3bc` | 50599057703 | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-backend@sha256:343fdd74f7bbc9d9577ea5a276a184e9268940eac2b4dcde1932dabf1591156c` | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-frontend@sha256:b8b438d6b3a1e42a3dba9f4ae369d2051a79f739912250f45f3df429ba26efd9` |

## 02 · Gdzie pracuje runner? (20 min)

5. **Przed startem:** namespace obserwacji w CLI i UI: `arc-runners` (`kubectl auth can-i watch pods` / `list pods` → yes/yes, `delete pods` → no); w Headlamp Allowed namespaces: `s00000`, `arc-runners` · stan puli bez danych cudzych zadań: `kubectl --namespace arc-runners get pods --output wide` → `No resources found` (2026-12-19 23:43:26 i 2026-12-20 07:29:55), w Headlamp Workloads → Pods w `arc-runners` pusta lista. Przyszłego runnera nie widać — pod powstaje dopiero po zgłoszeniu joba. Nazwa poda (`tdo-arc-runner-…`) to obiekt efemeryczny; kolumna `NODE` to maszyna klastra, na której działa.
6. **Korelacja:** run / podejście / job: [50596903630](https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj/actions/runs/50596903630), podejście 1, job `observe` (workflow „Obserwacja runnera”) · `RUNNER_NAME`: `tdo-arc-runner-4v27k` · `POD_NAME` i zgodny wiersz CLI: `Pod: tdo-arc-runner-4v27k`; w strumieniu `--watch`: `07:32:29 tdo-arc-runner-4v27k 0/2 Pending … <none>` → przypisanie do węzła-A → `Init:0/2` → `07:32:34 Init:1/2` → `07:32:35 PodInitializing` → `07:32:36 2/2 Running` · czym `Queued` różniło się od `Pending`? `Queued` to stan joba w GitHubie (utworzony 07:32:26, start 07:32:42 — 16 s); `Pending` to faza konkretnego poda w API Kubernetes (07:32:29–07:32:36, ok. 7 s) i mieści się w czasie `Queued`: GitHub czekał, aż runner w nowym podzie wystartuje i się zarejestruje.
7. **Headlamp:** ten sam pod w Workloads → Pods i w CLI: w pierwszej próbie (run 50596903630) zapisano tylko CLI, dlatego obserwację powtórzono: run [50599954221](https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj/actions/runs/50599954221), job `observe`, `Runner:`/`Pod: tdo-arc-runner-8422c`; ten sam pod otwarty w Headlamp (Workloads → Pods, namespace `arc-runners`) i w CLI `kubectl --namespace arc-runners get pod tdo-arc-runner-8422c -o custom-columns=NODE,PHASE,READY` · węzeł (zanonimizowany), faza, `Ready`: CLI: węzeł-A, `Running`, `True` (pierwszy odczyt 08:07:08 `Pending`/`False`, od 08:07:14 `Running`/`True`); Headlamp: Node węzeł-A, Status `Running`, Conditions `PodReadyToStartContainers`, `Initialized`, `Ready`, `ContainersReady`, `PodScheduled` — wszystkie `True` — zgodnie z CLI. Metryk CPU/pamięci w `arc-runners` brak · czas odczytu: CLI 08:07:08–08:08:41, Headlamp ok. 08:08 (warunki z wiekiem 1m); job `success` 08:08:43, `wait --for=delete pod/tdo-arc-runner-8422c` → `condition met` 08:08:43.
8. **Po zakończeniu:** wynik joba: `success` (07:34:03) · co stało się z konkretnym podem: `07:34:04 Completed → Terminating`, `kubectl --namespace arc-runners wait --for=delete pod/tdo-arc-runner-4v27k --timeout=2m` → `condition met` (07:34:05), następnie `get pod … --ignore-not-found --output name` → pusty wynik; nazwa była wcześniej widoczna, więc to nie literówka · co nadal przyjmuje zadania? Listener ARC (scale set `tdo-arc`) — pula pozostaje zarejestrowana w GitHubie i dla kolejnego joba tworzy nowy pod z inną nazwą (np. w kolejnych runach: `tdo-arc-runner-7ss4m`, `-8ffgb`, `-np7pc`).

## 03 · Pierwsze wdrożenie ręczne (60 min)

9. **Deployment backendu:** ścieżka w `k8s/` i digest: `k8s/backend-deployment.yaml`, obraz podstawiany przed `apply` przez `kubectl set image --local … backend="$BACK_A"` (`sha256:b8eeaf3f…`), w pliku znacznik `example.invalid/backend:render-first` · selektor vs etykieta: `selector.matchLabels: {app: backend}` = `template.metadata.labels: {app: backend}` · wynik rolloutu: `deployment "backend" successfully rolled out` (apply 07:35:07, koniec 07:35:48) · przebieg `started`/`ready`/restartów: `Pulled/Started` 07:35:13 → `Startup probe failed … connection refused` ×11 (07:35:14–07:35:34) → 07:35:36 `started=true`, zaraz `ready=true`, `restartCount=0`; rollout kończy się ok. 12 s później (`minReadySeconds`) · budżet startu i jego uzasadnienie: `startupProbe` co 2 s, próg 20 → teoretycznie ok. 40 s; aplikacja śpi 20 s przed `bind()`, zmierzono ok. 23 s od `Started` do pierwszego sukcesu, więc zapas jest ok. dwukrotny. Do pierwszego sukcesu sondy startowej readiness i liveness nie działają, więc powolny start nie kończy się restartem; restart widać jako wzrost `restartCount` i zdarzenie `Killing`.
10. **Sam backend:** port Service i `targetPort`: `port: 8080` o nazwie `http` → `targetPort: http` (nazwany port kontenera 8080) · gotowość endpointu: EndpointSlice `backend-…`: pod `backend-7f9d4df8f8-nmwpf`, `ready=true`, port `http` · lokalna ścieżka `backend:http/proxy/version`, HTTP, `component`, `git_sha`, `hostname`: `kubectl proxy --port=8001` → `GET /api/v1/namespaces/s00000/services/backend:http/proxy/version` → HTTP 200, `component=backend`, `git_sha=1c5ef0a8…b653b2` (= SHA_A), `hostname=backend-7f9d4df8f8-nmwpf`; bez `message` (`MESSAGE` nieustawione) · czy frontend już istniał? Nie — test o 07:36:06, frontend utworzony o 07:36:25.
11. **Frontend:** ścieżki obu manifestów: `k8s/frontend-deployment.yaml`, `k8s/frontend-service.yaml` · gotowość: rollout OK 07:36:30, EndpointSlice `frontend-…` `ready=true` · lokalny port: ten sam `kubectl proxy` na 127.0.0.1:8001 (`services/frontend:http/proxy/`) · własny SHA z `/revision.txt` i backendowy z `/api/version`: oba `1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2` (HTTP 200), w HTML „SHA frontendu: 1c5ef0a8…” · który proces rozwiązuje nazwę `backend`? Nginx w podzie frontendu (`proxy_pass http://backend:8080/version`) przez DNS klastra w namespace — nie przeglądarka ani laptop.
12. **Próba sond:** strumień `kubectl --namespace s00000 events --for pod/backend-7f9d4df8f8-nmwpf --watch` włączony przed pierwszym znacznikiem. Spadek gotowości odpowiada zdarzeniu `Warning Unhealthy … Readiness probe failed: HTTP probe failed with statuscode: 503`; restart — `Liveness probe failed … 503` (×3), potem `Normal Killing … Container backend failed liveness probe, will be restarted`, a po nim ponowne `Pulled/Created/Started` i `Startup probe failed` aż do startu. Przez tunel: HTML (`/`) cały czas HTTP 200; `/api/version` → 502 Bad Gateway z Nginx przy braku gotowości (07:37:11–07:37:17) oraz po restarcie kontenera (07:37:39–07:38:01). Przy samym błędzie liveness, przed `Killing`, `/api/version` nadal dawało 200 (readiness była dobra). `kubectl exec` działa dzięki `get pods/exec` (kubectl 1.36 łączy się przez WebSocket).

| Komponent | CPU i RAM: requests / limits | startupProbe: ścieżka, okres, próg | readinessProbe: ścieżka, okres, próg | livenessProbe: ścieżka, okres, próg |
|---|---|---|---|---|
| backend | 100m, 48Mi / 250m, 96Mi | HTTP `/healthz`, 2 s, 20 | HTTP `/readyz`, 2 s, 1 | HTTP `/healthz`, 5 s, 3 |
| frontend | 50m, 32Mi / 150m, 64Mi | exec `pidof nginx`, 2 s, 20 | exec `test -s /site/index.html`, 2 s, 1 | exec `pidof nginx`, 5 s, 3 |

| Próba na backendzie | UID | `started` / `Ready` | `restartCount` | Gotowy endpoint? | Zdarzenie i/lub wynik HTTP |
|---|---|---|---:|---|---|
| Przed awarią (07:37:03) | `2d31810c-83af-407a-8c90-cfe70ab22072` | true / true | 0 | tak | `/api/version` 200, SHA_A |
| `/readyz` niedostępne (touch 07:37:08, odczyt 07:37:14) | `2d31810c-…` | true / false (`0/1 Running`) | 0 | nie (`ready=false`, pod nadal w EndpointSlice) | `Readiness probe failed … 503`; `/` 200, `/api/version` 502 |
| Po naprawie readiness (rm 07:37:15, odczyt 07:37:20) | `2d31810c-…` | true / true | 0 | tak | `/api/version` 200 od 07:37:18 |
| `/healthz` niedostępne po starcie (touch 07:37:27) | `2d31810c-…` | 07:37:40: false / false | 1 | nie | `Liveness probe failed` 07:37:28/33/38, `Killing` 07:37:38; `/api/version` 200 do 07:37:38, potem 502 |
| Po restarcie i powrocie (07:38:02) | `2d31810c-…` (ten sam pod) | true / true | 1 | tak | `/api/version` 200, SHA_A; `lastState.terminated`: Completed, exit 0, 07:37:38; nowy proces usunął znacznik |

## 04 · Dwie strategie pod ruchem (40 min)

13. **Punkt przywracania:** para A i B w tabeli wydań · gdzie zachowano A: pełne digesty `BACK_A`/`FRONT_A` zapisane lokalnie (plik ignorowany przez git) i w tabeli; obrazy dostępne w GHCR po digeście (tag `:1c5ef0a…` mógł się przesunąć, digest nie). B to commit `21e2ba5` ze zmienionym zdaniem w `frontend/index.html` („Wersja strony (SHA frontendu):”) · koszt dodatkowego poda a wolna kwota: przed zmianą `requests.cpu 150m/300m`, `pods 2/6`, `requests.memory 80Mi/512Mi`; drugi backend dokłada 100m/48Mi → 250m, 3 pody, 128Mi — mieści się. Deploy z CI zmieniający oba komponenty naraz: 300m/160Mi — dokładnie limit CPU · próbka kontrolna (UTC, HTTP, SHA A, pod): 07:39:26, 200, `1c5ef0a8…b653b2`, `backend-7f9d4df8f8-nmwpf`.
14. **RollingUpdate A → B:** czas `apply` i końca rolloutu (UTC): 07:39:51 / 07:40:32 · które pody były jednocześnie gotowe w EndpointSlice? `backend-7f9d4df8f8-nmwpf` (A) i `backend-767594846c-q2wk7` (B) — 07:40:20–07:40:32 (12 s = `minReadySeconds`); nowy pod w slice od 07:39:57 z `ready=false` · jakie pary SHA/pod odpowiedziały w tym oknie? Oba: 5× SHA_A/`nmwpf`, 7× SHA_B/`q2wk7`, naprzemiennie (ostatnie A o 07:40:28) · status rolloutu: `deployment "backend" successfully rolled out`.
15. **Recreate A → B:** potwierdzenie gotowego A przed zmianą: po powrocie do A 07:46:06 HTTP 200, SHA_A, `backend-7f9d4df8f8-656r8`; EndpointSlice 07:46:23 `656r8 ready=true`. W pliku `strategy: {type: Recreate}` bez `rollingUpdate`; jeden zapis zmienił strategię i obraz · czas `apply` i końca rolloutu (UTC): 07:46:30 / 07:47:11 · okres bez gotowego backendu i odpowiadające mu wiersze z Nginx: 07:46:31 (stary pod `ready=false`, slice `<none>`) – 07:46:59 (nowy `backend-767594846c-q8g67` `ready=true`), ok. 28 s; w tym czasie 25 wierszy `502` (strona błędu Nginx, bez JSON), żadnego `000` — tunel i Nginx działały, brakowało tylko gotowego backendu · po pomiarze potwierdzenie pełnej pary B: frontend → B (apply 07:48:09, rollout OK), 07:48:15: `/revision.txt` = SHA_B (200), `/api/version` `git_sha` = SHA_B (200).
16. **Powrót do A:** faktyczne digesty i strategia obu Deploymentów: backend `…backend@sha256:b8eeaf3f9b6efa145cdc708fb388884259e1b147f192217e4ceb1516db3c69b7`, frontend `…frontend@sha256:97fc5e57e87efaa1ab94d12b969ddffe7bb180f24af83d0c286485d8121475af`, oba `RollingUpdate` z `maxSurge: 1, maxUnavailable: 0` (bez przebudowy obrazów) · obie gotowości: rollouty OK 07:49:06, `readyReplicas` 1/1; `rollout history deployment/backend` — rewizje 4 i 5 · kody i SHA z HTTP po przywróceniu: `/revision.txt` 200 SHA_A, `/api/version` 200 SHA_A (`backend-7f9d4df8f8-kbjzr`), backend `/version` 200 SHA_A.

Warunki wspólne: ten sam `kubectl proxy` i URL `http://127.0.0.1:8001/api/v1/namespaces/$NS/services/frontend:http/proxy/api/version`, pauza `sleep 1` po każdym żądaniu, limit pojedynczego żądania `curl -m 2` i limit całej serii 90 s. Faktyczne wartości: RollingUpdate 07:39:48–07:41:17 (80 prób), Recreate 07:46:27–07:47:56 (80 prób); odstęp między startami żądań 1–2 s.

Pełne serie: [`pomiary/rolling.log`](pomiary/rolling.log), [`pomiary/recreate.log`](pomiary/recreate.log). Wycinki (czas startu UTC, kod, `git_sha`, `hostname`):

```text
rolling.log — przed zmianą
07:39:48	200	1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2	backend-7f9d4df8f8-nmwpf
rolling.log — w trakcie (oba pody gotowe)
07:40:20	200	1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2	backend-7f9d4df8f8-nmwpf
07:40:21	200	21e2ba5da96ecb2ebcaf41b44b0d4294b7396d47	backend-767594846c-q2wk7
07:40:22	200	1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2	backend-7f9d4df8f8-nmwpf
07:40:24	200	21e2ba5da96ecb2ebcaf41b44b0d4294b7396d47	backend-767594846c-q2wk7
07:40:28	200	1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2	backend-7f9d4df8f8-nmwpf
07:40:29	200	21e2ba5da96ecb2ebcaf41b44b0d4294b7396d47	backend-767594846c-q2wk7
rolling.log — po zmianie
07:41:17	200	21e2ba5da96ecb2ebcaf41b44b0d4294b7396d47	backend-767594846c-q2wk7

recreate.log — przed zmianą
07:46:27	200	1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2	backend-7f9d4df8f8-656r8
recreate.log — w trakcie
07:46:32	502	-	-
07:46:59	502	-	-
recreate.log — po zmianie
07:47:00	200	21e2ba5da96ecb2ebcaf41b44b0d4294b7396d47	backend-767594846c-q8g67
07:47:56	200	21e2ba5da96ecb2ebcaf41b44b0d4294b7396d47	backend-767594846c-q8g67
```

Zliczenia `liczba / kod / SHA / pod` z **całych** plików (`awk -F'\t' '{print $2" / "$3" / "$4}' plik | sort | uniq -c`):

```text
rolling.log:
  33 200 / 1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2 / backend-7f9d4df8f8-nmwpf
  47 200 / 21e2ba5da96ecb2ebcaf41b44b0d4294b7396d47 / backend-767594846c-q2wk7
recreate.log:
   4 200 / 1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2 / backend-7f9d4df8f8-656r8
  51 200 / 21e2ba5da96ecb2ebcaf41b44b0d4294b7396d47 / backend-767594846c-q8g67
  25 502 / - / -
```

| Strategia | Czas pomiaru UTC od–do | Liczba prób | 200 z SHA A | 200 z SHA B | Inne 200 | 5xx wg kodu | Inne kody HTTP | 000 |
|---|---|---:|---:|---:|---:|---|---|---:|
| RollingUpdate | 07:39:48–07:41:17 | 80 | 33 | 47 | 0 | 0 | 0 | 0 |
| Recreate | 07:46:27–07:47:56 | 80 | 4 | 51 | 0 | 502: 25 | 0 | 0 |

Czy w obu wierszach suma kategorii zgadza się z liczbą zapisanych prób? Tak: 33 + 47 = 80 oraz 4 + 51 + 25 = 80. Której gwarancji nie można wyprowadzić ze skończonej liczby próbek? Że żaden klient nie dostał błędu przy RollingUpdate — próbki co ok. 1 s nie wykluczają krótkich przerw ani błędów pomiędzy żądaniami czy dla innych połączeń; brak 5xx w 80 próbach to obserwacja, nie dowód ciągłości.


## 05 · Od odczytu do deployu OIDC (35 min)

17. **Job czytelnika:** link/ID ręcznego runu: [50598406063](https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj/actions/runs/50598406063) (workflow „Smoke – odczyt podów”, `.github/workflows/read-pods.yml`, job `read-pods` na `tdo-arc-runner-7ss4m`, environment `lab-readonly`) · potwierdzenie odczytu własnej listy podów: w logu `--token="***"` i lista `backend-7f9d4df8f8-kbjzr`, `frontend-6dd87f9f5c-6z227` (Running) — zgodna z laptopem o 07:51:45 · minimalny czasownik RBAC i zasób: `list` na `pods` (`kubectl get pods` bez nazwy) · potwierdzenie usunięcia repozytoryjnego `K3S_READ_TOKEN` po próbie (bez wartości): usunięty 07:51:55, `gh secret list` pusty. Token tylko w kroku, bez `id-token: write` i bez zapisu.
18. **OIDC:** job i Environment: `deploy` w `ci.yml`, `needs: [frontend, backend]`, `environment: lab`, `permissions: {contents: read, id-token: write}`, workflow z `concurrency: {group: release-${{ github.ref }}, cancel-in-progress: false}`; pierwsza próba tylko z logowaniem: run [50598630620](https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj/actions/runs/50598630620) · oczekiwany odbiorca: `tdo-k3s` · tożsamość z `auth whoami` po anonimizacji: `tdo:github:shihan-project/tdo-2026-tdo-lab05-s00000`, grupy `[system:authenticated]` · `can-i patch deployments` w swoim namespace / `kube-system`: yes / no · co powiązało job z przydziałem? Token OIDC wystawiony przez GitHub dla tego repozytorium i Environment `lab` z odbiorcą `tdo-k3s`; API K3s ufa wystawcy GitHuba, mapuje token na użytkownika `tdo:github:<repozytorium>`, a RoleBinding w namespace stanowiska nadaje mu rolę deployu. `id-token: write` pozwala tylko poprosić o token — o przyjęciu decyduje zaufanie, o prawach RBAC.
19. **Deploy:** link do czterech własnych manifestów i workflow: [`k8s/`](https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj/tree/main/k8s) (`backend-deployment.yaml`, `backend-service.yaml`, `frontend-deployment.yaml`, `frontend-service.yaml`), [`.github/workflows/ci.yml`](https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj/blob/main/.github/workflows/ci.yml) · wyjścia `needs` vs obrazy w obu Deploymentach: run [50598766205](https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj/actions/runs/50598766205) (commit `7e3f7f6`): wyjścia `…backend@sha256:c72547fe…` i `…frontend@sha256:5a53776e…` = `spec.template…image` obu Deploymentów; w wydaniu C analogicznie (tabela wydań) · wynik obu rolloutów: `deployment "backend" successfully rolled out`, `deployment "frontend" successfully rolled out` · w jobie OIDC: SHA z backendu (`/version`), frontendu (`/revision.txt`) i z jego `/api/version`: krok „Odczyt wersji po wdrożeniu” w runie 50599057703 (przez `kubectl get --raw …/services/{backend,frontend}:http/proxy/…`) — wszystkie trzy `f8a0985dcca83783556d281aec628840a993c3bc` = `GITHUB_SHA`.
20. **Odbiór pushu:** link/ID runu: [50599057703](https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj/actions/runs/50599057703) (push 07:57:08, commit `f8a0985` „frontend: opis odpowiedzi backendu na stronie (wydanie C)”; joby: build na `tdo-arc-runner-g55wd`/`-9q94v`, deploy na `tdo-arc-runner-np7pc`) · wiersz C tabeli wydań uzupełniony · czy po pushu było konieczne ręczne `apply`? Nie · co potwierdza każdy z poniższych odczytów? Backend `/version` — działający obraz Pythona z tego commita; `revision.txt` — działający obraz Nginx z tego commita; `/api/version` przez frontend — że ten Nginx przez Service `backend` trafia do backendu z tego samego wydania (pełna ścieżka). Oba digesty w Deploymentach = wyjścia runu 50599057703. Późniejszy commit z tym raportem wypchnięto z `[skip ci]`, więc nie uruchomił CI ani deployu — wydaniem w klastrze pozostaje C (`f8a0985`).

| Odczyt po ostatnim pushu | HTTP | Pełny SHA z odpowiedzi | Porównanie z `GITHUB_SHA` |
|---|---:|---|---|
| Laptop → `kubectl proxy` → backend `/version` | 200 | `f8a0985dcca83783556d281aec628840a993c3bc` | zgodny (08:00:08) |
| Laptop → ten sam `kubectl proxy` → `frontend:http/proxy/revision.txt` | 200 | `f8a0985dcca83783556d281aec628840a993c3bc` | zgodny (08:00:08) |
| Laptop → ten sam frontend → `/api/version` | 200 | `f8a0985dcca83783556d281aec628840a993c3bc` | zgodny (08:00:08) |

Na koniec: aplikacja gotowa do odbioru — oba Deploymenty na wydaniu C, o 08:09:21 backend `/version`, frontend `/revision.txt` i `/api/version` zwracają HTTP 200 i SHA `f8a0985dcca83783556d281aec628840a993c3bc`; `kubectl proxy`, port-forward do Headlamp i strumienie `--watch` zakończone; sesja Headlamp zamknięta (wylogowanie).
