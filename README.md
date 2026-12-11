# Integrator SN

**Skill do Claude, z którym rozmawiasz jak z ekspertem.** Najpierw około 15 minut rozmowy na interaktywnych ekranach, potem przegląd Twojego konta Claude i plan: co włączyć, co połączyć, co już działa, a co nie. Na koniec dostajesz dashboard i gotowy opis siebie, który wkleisz do innego asystenta AI.

Wersja 0.2.2 · grudzień 2026 · za darmo · po polsku

*A free, Polish-language skill for Claude. The interview and all screens are in Polish.*

## Pobierz

- **[integrator-sn-v0.2.2.zip](https://github.com/manageby/integrator-sn/raw/main/integrator-sn-v0.2.2.zip)** to skill gotowy do wgrania. Nie rozpakowuj go.
- **[Instrukcja instalacji (PDF)](Integrator-SN-instrukcja-instalacji.pdf)** prowadzi krok po kroku i podpowiada, co zrobić, gdy coś nie działa.

## Co robi

1. **Rozmawia zamiast kazać wypełniać formularz.** Pyta o pracę albo zainteresowania, codzienność, narzędzia, to, co zabiera Ci czas, współpracę, cele i styl pracy. Dopytuje, gdy odpowiedź jest zbyt ogólna, pomija to, co Cię nie dotyczy, i pilnuje, żeby całość zamknęła się w kwadransie.
2. **Trzyma profil u Ciebie.** Odpowiedzi zapisuje tylko w folderze, który sam wskażesz. Każde pytanie możesz pominąć.
3. **Przegląda konto Claude.** Sprawdza pluginy, konektory, skille i zadania cykliczne, testuje połączenia i poleca integracje dopasowane do tego, co mówiłeś. Każda rekomendacja przechodzi przez filtr opłacalności: czas, jakość, skalowalność, ryzyko i wygoda pracy. Skrypt odrzuca te, które nic nie dają albo czymś grożą.
4. **Zostawia plan na piśmie.** Dashboard pokazuje zadania, to, co działa i nie działa, mapy powiązań oraz opis do wklejenia w inne AI.

Skill ma też swój charakter. Jaki? Sprawdź sam.

## Jak jest zbudowany

Jeden skill, dwie warstwy:

- **Warstwa 1, nadzorca rozmowy**, decyduje, *jak* i *w jakiej kolejności* toczy się wywiad: tempo, ton, pytania dodatkowe, pomijanie zbędnych kroków.
- **Warstwa 2, narzędzia**, decyduje, *co* zostaje zapisane, policzone i polecone: ekrany, profil, analiza konta, rekomendacje i dashboard.

Każda warstwa ma osobny stan i swoje zasady. Gdy coś się ze sobą gryzie, pierwszeństwo mają bezpieczeństwo i prywatność, potem zadanie, potem Twoja decyzja, a dopiero na końcu styl prowadzenia. Styl rozmowy nigdy nie zmienia danych.

## Wymagania

- Konto Claude, na którym można wgrywać własne skille. Według centrum pomocy Claude mają tę możliwość plany Free, Pro, Max i Ultra. Na kontach Team i Enterprise skille musi włączyć organizacja.
- Włączone wykonywanie kodu i tworzenie plików.
- Do pełnego działania aplikacja Claude na komputerze z podpiętym folderem. W zwykłym czacie wywiad też działa, ale bez interaktywnych ekranów i z ograniczonym przeglądem konta. Na starcie skill sam mówi, co w danej rozmowie zadziała w pełni.

## Szybka instalacja

1. Pobierz `integrator-sn-v0.2.2.zip` i nie rozpakowuj go.
2. W Claude otwórz **Customize → Skills**, kliknij **+**, potem **Create skill** i **Upload a skill**, a następnie wskaż plik.
3. Sprawdź, czy przełącznik przy `integrator-sn` jest włączony.
4. W nowej rozmowie napisz: **integrator sn**.

Szczegóły i rozwiązywanie problemów są w [instrukcji PDF](Integrator-SN-instrukcja-instalacji.pdf).

## Prywatność i bezpieczeństwo

- Odpowiedzi zapisują się tylko w folderze, który wskażesz. Skill nie ma mechanizmu wysyłki do autora, Twojego pracodawcy ani innych firm.
- Prawdziwe zmiany na koncie, np. połączenie aplikacji, instalacja czy zadanie cykliczne, skill wykonuje dopiero po Twoim wyraźnym „tak”.
- Skill nie pyta o hasła, numery kont, dokumenty tożsamości ani dane o zdrowiu.
- Skrypty w paczce korzystają tylko ze standardowej biblioteki Pythona i nie łączą się z internetem. Dashboard pobiera jedynie bibliotekę Mermaid do rysowania map (z cdn.jsdelivr.net, z kontrolą sumy SRI).
- Sama rozmowa, jak każda rozmowa z Claude, jest przetwarzana na zasadach Twojego konta, a na koncie firmowym także zasad organizacji.
- Instaluj skille tylko z zaufanych źródeł. Przed wgraniem możesz przejrzeć archiwum: są w nim pliki tekstowe, ekrany HTML i skrypty Python.

## Licencja

[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) z dodatkowym zezwoleniem autora, pełna treść w [LICENSE.md](LICENSE.md). W skrócie: używasz za darmo, także w pracy i w firmie. Przekazujesz dalej tylko w niezmienionej postaci i z informacją o autorze. Nie sprzedajesz i nie rozpowszechniasz zmienionych wersji.

## Autor

**Radosław Peliński · ManageBy**, Amazon, e-commerce i praca z Claude
[LinkedIn](https://www.linkedin.com/in/manageby/) · managebyrp@gmail.com

Uwagi i pomysły chętnie przeczytam na LinkedIn.

## Zmiany

**0.2.2 (grudzień 2026)**

- Poprawka: w niektórych wersjach aplikacji kliknięcie w odpowiedź nie dawało widocznego efektu. Ekrany mają teraz zapasowe kolory, więc zaznaczenie widać zawsze.
- Przy każdej odpowiedzi widać rodzaj wyboru: kółko oznacza jedną odpowiedź, kwadrat — kilka.
- Ekrany działają dalej, nawet gdy dane z wcześniejszych kroków dotrą uszkodzone.

**0.2.1 (grudzień 2026)**

- Na starcie skill sprawdza, jakie narzędzia ma rozmowa, mówi, co zadziała w pełni, a brakujące części przeglądu oznacza jako „brak danych”.
- Licencja CC BY-NC-ND 4.0 z zezwoleniem na używanie w pracy i w firmie.
- Uporządkowana nazwa licznika skilli domenowych (wcześniejsze analizy nadal się porównują).
- Instrukcja PDF z aktualnymi informacjami o planach i licencji.
