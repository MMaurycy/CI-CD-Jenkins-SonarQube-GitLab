# Automatyzacja procesu CI/CD z analizą jakości kodu

**Jenkins · SonarQube · GitLab CE · Trivy · Gitleaks · Cosign · Prometheus/Grafana, wszystko on-premise w rootless Podmanie**

Projekt zespołowy na przedmiot *Pracownia Problemowa II*, Wydział Elektrotechniki i Informatyki
Politechniki Rzeszowskiej (grudzień 2026).

📄 **[Sprawozdanie (PDF, 86 s.)](sprawozdanie-cicd.pdf)**

## O projekcie

Celem było zbudowanie darmowego środowiska CI/CD działającego lokalnie, które po każdej zmianie
w repozytorium automatycznie sprawdza kod, buduje obraz aplikacji i blokuje wydanie, gdy któraś
kontrola nie przejdzie. Całość działa na jednym laptopie w kontenerach rootless Podmana:

| Obszar | Narzędzie |
|---|---|
| Repozytorium i Container Registry | GitLab CE |
| Orkiestracja (kontroler + 2 agenty) | Jenkins |
| Jakość kodu, bramka jakości, analiza gałęzi | SonarQube Community Build + Community Branch Plugin |
| Podatności i sekrety | Trivy, Gitleaks |
| Podpis obrazu i SBOM | Cosign |
| Monitoring i alerty | Prometheus, Grafana, Alertmanager |

## Jak działa pipeline

- Push na `main`, `test`, `prod`, `release-*` lub `demo-*` uruchamia na agencie budującym
  pipeline z 11 etapami. Oprócz lintu i testów build mogą zatrzymać cztery kontrole: Gitleaks,
  Trivy (zależności), bramka jakości SonarQube i Trivy (obraz).
- Tylko zielony build gałęzi `main` przekazuje obraz do zadania wydania na osobnym agencie.
  Zadanie wydania ponownie skanuje archiwum, publikuje obraz w rejestrze, podpisuje go razem
  z SBOM i wdraża po digeście. Gdy test dymny nie przejdzie, przywraca poprzednią wersję.
- Tagi wersji i zewnętrzne repozytoria analizuje się na żądanie (zadanie `sonar-skan`
  przeskanowało osiem projektów z GitHuba).

## Wyniki w skrócie

- Wszystkie przygotowane scenariusze kontrolne dały oczekiwany wynik.
- W pięciu przykładach zaszytych sekretów SonarQube i Gitleaks razem wskazały wszystkie
  przypadki; podatną zależność wykrył Trivy jeszcze przed instalacją zależności.
- Skrypt testów wydania: 14/14 prób (11 oczekiwanych odmów lub rollbacków i 3 przypadki poprawne).
- Build gałęzi bez wydania trwa ok. 30 s, a build `main` z podpisanym wydaniem 53–74 s.

## Spis treści sprawozdania

1. Cel i zakres projektu
2. Przegląd pojęć
3. Analiza i wybór narzędzi
4. Architektura środowiska i model zagrożeń
5. Implementacja
6. Testy i wyniki
7. Przebieg prac
8. Bezpieczeństwo i ograniczenia
9. Wnioski i kierunki rozwoju

Załączniki: `compose.yaml`, `Jenkinsfile`, `Jenkinsfile.release`, `release.sh`, `deploy.sh`.

---

Autor: Marcin Przybylski. Prowadzący: dr Andrzej Paszkiewicz.
