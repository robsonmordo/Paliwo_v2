# ⛽ Paliwo — Aplikacja na Androida

Lekka aplikacja działająca w **100% offline** do liczenia kosztów przejazdu, bezpiecznego tankowania na paliwomatach oraz prowadzenia historii paragonów z podsumowaniami.

## Funkcje
- **Trasa** — wybór auta z garażu (lub wpisanie spalania na sucho), 3 cykle spalania (*Trasa / Miasto / Mieszany*), opcja *W obie strony (×2)*, podział kosztu na pasażerów, zapamiętywanie cen paliw i obsługa walut.
- **Paliwomat** — podziałka baku jak na zegarach (`Rezerwa` – `7/8`) + płynny suwak, limit 80% dla butli LPG, pole rabatu na litrze (np. `-0,22 PLN/L` jak na MOYA), bufor bezpieczeństwa (np. `-3 L`) i zaokrąglanie kwoty w dół, żeby nie przelać.
- **Paragony** — historia tankowań z automatycznym przeliczaniem 3 pól (*Cena/L*, *Litry*, *Kwota*) oraz **wpisywaniem stanu licznika (km)**, na podstawie którego aplikacja sama wylicza przejechany dystans i realne spalanie między tankowaniami, plus podsumowania **tygodniowe, miesięczne, roczne i całościowe** i wykres wydatków.
- **Garaż** — wspólna baza aut dla wszystkich modułów, kopia zapasowa JSON oraz eksport paragonów do CSV.
- **3 motywy kolorystyczne** — Ciemny, Jasny oraz **Paliwo** (żółto-czarny motyw spójny z ikoną aplikacji).
- **Udostępnianie wyliczeń** — wysyłanie podsumowań kosztów na **Messenger, WhatsApp, SMS** lub kopiowanie do schowka.

---

## Jak wygenerować aplikację na GitHubie (2 sposoby)

### Sposób 1: Automatyczny plik `Paliwo.apk` prosto z GitHuba (Zalecany)
Nie musisz instalować Android Studio ani niczego na komputerze — GitHub sam skompiluje plik `.apk` z Twoją ikoną:

1. Utwórz nowe repozytorium na GitHubie (np. `paliwo-app`).
2. Rozpakuj ten plik ZIP i wrzuć **całą jego zawartość** (łącznie z ukrytym folderem `.github`) do repozytorium na GitHubie (przez `git push` albo przycisk **Add file → Upload files**; upewnij się, że wrzucasz pliki ze środka folderu, a nie sam plik `.zip`).
3. Wejdź w zakładkę **Actions** w swoim repozytorium na GitHubie.
4. Poczekaj ok. 2–3 minuty, aż workflow **„Zbuduj Android APK (Paliwo)”** zapali się na zielono (✅).
5. Kliknij w ukończony proces, zjedź na dół do sekcji **Artifacts** i pobierz **Paliwo-Android-APK**.
6. Rozpakuj pobrany plik, prześlij `Paliwo.apk` na telefon z Androidem i zainstaluj.

> **Uwaga:** Jeśli wrzucasz pliki przez przeglądarkę (Upload files) i nie widzisz ukrytego folderu `.github` na dysku, włącz w Eksploratorze Windows opcję „Pokaż ukryte elementy” lub utwórz plik `.github/workflows/build-apk.yml` ręcznie na GitHubie (przycisk *Add file → Create new file*).

---

### Sposób 2: GitHub Pages (PWA bez pobierania APK lub pod WebIntoApp)
1. Po wrzuceniu plików do repozytorium wejdź w **Settings → Pages**.
2. W sekcji **Build and deployment → Branch** wybierz `main` (folder `/ (root)`) i kliknij **Save**.
3. Po minucie dostaniesz adres swojej aplikacji (np. `https://twoj-login.github.io/paliwo-app/`).
4. Otwórz ten link na telefonie w Chrome → menu (3 kropki) → **Dodaj do ekranu głównego / Zainstaluj aplikację**. Apka zainstaluje się z Twoją ikoną i będzie działać offline!
5. Ten sam link możesz też wkleić do generatorów typu **PWABuilder** lub **WebIntoApp**.
