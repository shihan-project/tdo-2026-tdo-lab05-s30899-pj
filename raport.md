# ARC + K3s — raport od commita do HTTP

Data: 20.12.2026 · repozytorium aplikacji: https://github.com/shihan-project/tdo-2026-tdo-lab05-s30899-pj

Czasy w UTC, namespace zapisany jako `s00000`.

## 01 · Dwa obrazy z jednego commita (20 min)

1. **Punkt odniesienia:** run 47630898816 na `ubuntu-latest`, SHA `1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2`, joby `frontend / build` i `backend / build`. SHA trafia do builda przez `--build-arg GIT_SHA`. Backend zapisuje go do `/app/REVISION` i zwraca w `/version`, frontend do `/site/revision.txt`, który Nginx serwuje i wstawia na stronę.
2. **Zmiana wykonawcy:** zmienna repo `CI_RUNNER=tdo-arc`, czytana w `runs-on` w `build-image.yml`. Run 49585502301 na tym samym SHA. W „Set up job” runnery `tdo-arc-runner-wqs4h` (frontend) i `tdo-arc-runner-k7w7q` (backend). Ten sam commit, zmienił się tylko wykonawca.
3. **Publikacja:** joby `frontend / build` i `backend / build`, logowanie do ghcr.io przez `GITHUB_TOKEN` joba z uprawnieniem `packages: write`.
4. **Anonimowy pull:** oba pakiety są Public. Po `docker logout ghcr.io` oba `docker pull` po digeście przeszły. Sam `Running` nie wystarcza, bo obraz mógł już być na węźle.

| Wydanie | Pełny SHA commita | Run publikacji | Pełny `ghcr.io/…@sha256:…` backendu | Pełny `ghcr.io/…@sha256:…` frontendu |
|---|---|---|---|---|
| A (własne) | `1c5ef0a8f6705178a4f7be08db19c0a4b1f653b2` | 49585502301 | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-backend@sha256:b8eeaf3f9b6efa145cdc708fb388884259e1b147f192217e4ceb1516db3c69b7` | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-frontend@sha256:97fc5e57e87efaa1ab94d12b969ddffe7bb180f24af83d0c286485d8121475af` |
| B | `21e2ba5da96ecb2ebcaf41b44b0d4294b7396d47` | 50597435644 | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-backend@sha256:ceea4ffd5bc748ec0f34aaa889dbf327f8a0f736d67320c36ca2deb0e0ebe8de` | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-frontend@sha256:1d4ca7478db8ba929276e5ae5993a0b4bcf1d9c3631f2b4d3f1db5aefaab673f` |
| C | `f8a0985dcca83783556d281aec628840a993c3bc` | 50599057703 | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-backend@sha256:343fdd74f7bbc9d9577ea5a276a184e9268940eac2b4dcde1932dabf1591156c` | `ghcr.io/shihan-project/tdo-2026-tdo-lab05-s30899-pj-frontend@sha256:b8b438d6b3a1e42a3dba9f4ae369d2051a79f739912250f45f3df429ba26efd9` |

## 02 · Gdzie pracuje runner? (20 min)

5. **Przed startem:** namespace `arc-runners` w CLI i w Headlampie. Na starcie żadnych podów.
6. **Korelacja:** run 50596903630, job `observe`. `RUNNER_NAME` i `POD_NAME` to `tdo-arc-runner-4v27k`, ten sam pod był w `get pods --watch`. Job wisiał w Queued ok. 16 s, a sam pod był Pending ok. 7 s, czyli Pending to tylko część czekania.
7. **Headlamp:** obserwację powtórzyłem (run 50599954221, pod `tdo-arc-runner-8422c`). W Headlampie i w CLI ten sam węzeł, Running, Ready True. Odczyt ok. 08:08.
8. **Po zakończeniu:** job success, pod przeszedł w Terminating i zniknął (`wait --for=delete` → condition met). Nowe joby nadal przyjmuje ARC, tylko na nowym podzie z inną nazwą.

## 03 · Pierwsze wdrożenie ręczne (60 min)

9. **Deployment backendu:** `k8s/backend-deployment.yaml`, digest A wstawiany przez `kubectl set image --local`. Selektor i etykieta `app: backend`. Rollout OK. Startup probe nie przechodziła przez ok. 20 s (aplikacja czeka przed startem), potem pod był started i ready, 0 restartów. Budżet 20 × 2 s = 40 s daje zapas.
10. **Sam backend:** Service `http` 8080 → `targetPort: http`. Endpoint gotowy. Przez `kubectl proxy` HTTP 200, `component=backend`, `git_sha` = SHA_A, `hostname=backend-7f9d4df8f8-nmwpf`. Frontendu jeszcze nie było.
11. **Frontend:** `k8s/frontend-deployment.yaml` i `k8s/frontend-service.yaml`. Oba gotowe, sprawdzane przez `kubectl proxy` na 8001. `/revision.txt` i `/api/version` zwróciły SHA_A. Nazwę `backend` rozwiązuje Nginx w podzie frontendu.
12. **Próba sond:** przy `/readyz` było zdarzenie `Readiness probe failed` (503), pod 0/1 bez restartu, strona dalej 200, a `/api/version` 502. Przy `/healthz` trzy razy `Liveness probe failed`, potem `Killing` i restart kontenera. Po restarcie znowu 200.

| Komponent | CPU i RAM: requests / limits | startupProbe: ścieżka, okres, próg | readinessProbe: ścieżka, okres, próg | livenessProbe: ścieżka, okres, próg |
|---|---|---|---|---|
| backend | 100m, 48Mi / 250m, 96Mi | `/healthz`, 2 s, 20 | `/readyz`, 2 s, 1 | `/healthz`, 5 s, 3 |
| frontend | 50m, 32Mi / 150m, 64Mi | `pidof nginx`, 2 s, 20 | `test -s /site/index.html`, 2 s, 1 | `pidof nginx`, 5 s, 3 |

| Próba na backendzie | UID | `started` / `Ready` | `restartCount` | Gotowy endpoint? | Zdarzenie i/lub wynik HTTP |
|---|---|---|---:|---|---|
| Przed awarią | `2d31810c-83af-407a-8c90-cfe70ab22072` | true / true | 0 | tak | 200, SHA_A |
| `/readyz` niedostępne | ten sam | true / false | 0 | nie | Readiness probe failed, `/api/version` 502 |
| Po naprawie readiness | ten sam | true / true | 0 | tak | 200 |
| `/healthz` niedostępne po starcie | ten sam | false / false | 1 | nie | Liveness probe failed, Killing, 502 |
| Po restarcie i powrocie | ten sam | true / true | 1 | tak | 200, SHA_A |

## 04 · Dwie strategie pod ruchem (40 min)

13. **Punkt przywracania:** A zapisane jako digesty (tabela wydań). B to zmiana jednego zdania w `index.html`, commit `21e2ba5`. Zajęte było 150m z 300m CPU, dodatkowy backend to +100m, więc się mieści. Próbka przed zmianą: 200, SHA A.
14. **RollingUpdate A → B:** apply 07:39:51, koniec 07:40:32. Przez ok. 12 s oba pody były gotowe i odpowiadały na zmianę (5× A, 7× B). Rollout OK.
15. **Recreate A → B:** przed zmianą A był gotowy (200, SHA A). Apply 07:46:30, koniec 07:47:11. Przez ok. 28 s nie było gotowego backendu i Nginx zwracał 502. Potem frontend też na B, oba SHA_B.
16. **Powrót do A:** oba Deploymenty z powrotem na digestach A, strategia RollingUpdate. Oba gotowe, HTTP 200 z SHA_A.

Seria: ten sam `kubectl proxy`, URL `http://127.0.0.1:8001/api/v1/namespaces/$NS/services/frontend:http/proxy/api/version`, przerwa 1 s, `curl -m 2`, seria 90 s. Logi: `pomiary/rolling.log`, `pomiary/recreate.log`.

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

Sumy się zgadzają (80 i 80). Z próbek co sekundę nie wynika, że przy RollingUpdate żaden klient nie dostał błędu, widać tylko, że my go nie trafiliśmy.

## 05 · Od odczytu do deployu OIDC (35 min)

17. **Job czytelnika:** run 50598406063 (`read-pods.yml`). W logu lista moich podów, token zamaskowany. Potrzebny czasownik to `list` na `pods`. Sekret `K3S_READ_TOKEN` usunięty po próbie.
18. **OIDC:** job `deploy`, environment `lab`, odbiorca `tdo-k3s`. `auth whoami`: `tdo:github:shihan-project/tdo-2026-tdo-lab05-s00000`. `can-i patch deployments`: yes u siebie / no w `kube-system`. Token OIDC jest wydany dla tego repo i environmentu, a prawa w namespace daje RoleBinding.
19. **Deploy:** manifesty w `k8s/`, workflow `.github/workflows/ci.yml`. Run 50598766205: obrazy w Deploymentach takie jak outputy buildów, oba rollouty OK. W jobie odczyt przez `services/proxy` dał trzy razy SHA równe `GITHUB_SHA`.
20. **Odbiór pushu:** run 50599057703, wiersz C uzupełniony, bez ręcznego `apply`. `/version` potwierdza nowy backend, `revision.txt` nowy frontend, a `/api/version`, że frontend gada z nowym backendem. Commit z raportem ma `[skip ci]`, więc w klastrze zostaje C.

| Odczyt po ostatnim pushu | HTTP | Pełny SHA z odpowiedzi | Porównanie z `GITHUB_SHA` |
|---|---:|---|---|
| Laptop → `kubectl proxy` → backend `/version` | 200 | `f8a0985dcca83783556d281aec628840a993c3bc` | zgodny |
| Laptop → ten sam `kubectl proxy` → `frontend:http/proxy/revision.txt` | 200 | `f8a0985dcca83783556d281aec628840a993c3bc` | zgodny |
| Laptop → ten sam frontend → `/api/version` | 200 | `f8a0985dcca83783556d281aec628840a993c3bc` | zgodny |

Na koniec: aplikacja zostaje do odbioru, proxy i port-forward wyłączone, wylogowany z Headlampa.
