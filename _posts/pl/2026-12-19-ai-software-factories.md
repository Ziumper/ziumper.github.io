---
layout: post
title: "Software factories: jak w 2026 roku buduje się oprogramowanie z agentami AI"
date: 2026-12-19
tags: ai agents llm devops software-engineering
description: "Czym jest „software factory” w erze agentów AI, skąd wziął się termin „dark factory”, jakie praktyki naprawdę działają (specyfikacje, ADR-y, AGENTS.md, równoległe agenty, bramki weryfikacji) i jak zbudować własną małą fabrykę bez wielkiego budżetu."
thumbnail: assets/img/posts/ai-software-factories/thumbnail.svg
giscus_comments: true
toc:
  sidebar: left
---

Jeszcze dwa lata temu „AI w programowaniu” oznaczało podpowiadanie kolejnej linijki w edytorze.
Pod koniec 2026 roku coraz więcej zespołów mówi o **software factory**: systemie, w którym agenci AI
biorą zadania z backlogu, piszą kod, uruchamiają testy i otwierają pull requesty, a ludzie
głównie definiują, _co_ ma powstać, i sprawdzają, _czy_ powstało dobrze.

Wokół tematu jest sporo marketingu, więc w tym poście próbuję oddzielić to, co da się sprawdzić,
od obietnic. Omawiam:

- skąd wziął się termin i czym jest „dark factory”,
- pięć poziomów autonomii według Dana Shapiro,
- z jakich elementów składa się taka fabryka,
- jaką rolę grają w niej ADR-y, czyli zapisane decyzje architektoniczne,
- najważniejsze trendy 2026 roku i to, co mówią (a czego nie mówią) dane,
- jak zbudować małą fabrykę we własnym projekcie, krok po kroku.

{% include figure.liquid path="assets/img/posts/ai-software-factories/hero-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks: zgłoszenia jadą taśmą do fabryki, z której wychodzą stosy pull requestów, a przerażony programista pyta, kto to wszystko przeczyta" zoomable=true %}

## Skąd ten termin?

Pojęcie „fabryki oprogramowania” jest dużo starsze niż LLM-y. Bob Bemer pisał o nim już w 1968 roku,
a w latach 70. i 80. firmy takie jak Hitachi czy Toshiba budowały „fabryki” oparte na standaryzacji,
ponownym użyciu kodu i ściśle zdefiniowanym procesie. Chodziło o to samo co dziś: żeby wytwarzanie
oprogramowania było powtarzalne, a nie zależne od pojedynczych rzemieślników.

W 2026 roku termin wrócił w nowym znaczeniu. Dwa teksty z początku roku nadały mu kształt:

- **Dan Shapiro**, [_The Five Levels: from Spicy Autocomplete to the Software Factory_](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/)
  (23 stycznia 2026): skala autonomii wzorowana na poziomach samochodów autonomicznych.
  Z tego tekstu pochodzi określenie **dark factory**.
- **StrongDM**, [_Software Factories And The Agentic Moment_](https://factory.strongdm.ai/)
  (Justin McCarthy, 6 lutego 2026): opis działającej fabryki z dwiema radykalnymi zasadami:
  _„Code must not be written by humans”_ i _„Code must not be reviewed by humans”_.

Dobra robocza definicja pochodzi z listy [awesome-software-factories](https://github.com/varun1505/awesome-software-factories):
to systemy, które uruchamiają agentów AI autonomicznie, równolegle i w pętli, żeby zamienić backlog
w działające oprogramowanie. Od razu dodaje się tam ważne zastrzeżenie: **pojedynczy agent
w terminalu to jeszcze nie fabryka**. Fabryka zaczyna się wtedy, gdy praca płynie przez
powtarzalny proces bez ręcznego prowadzenia każdego kroku.

### Skąd nazwa „dark factory”?

To nawiązanie do przemysłu. _Lights-out manufacturing_ to zakłady, w których roboty pracują
bez ludzi, więc można zgasić światło. W oprogramowaniu „ciemna fabryka” to system, który na wejściu
dostaje specyfikację, a na wyjściu oddaje działające oprogramowanie, bez człowieka piszącego
i czytającego kod.

## Pięć poziomów autonomii

Skala Shapiro dobrze porządkuje rozmowę, bo pozwala zapytać „na którym poziomie jesteśmy?”
zamiast spierać się, czy „używamy AI”:

| Poziom | Analogia z motoryzacji          | Jak wygląda praca                                                                                  |
| ------ | ------------------------------- | -------------------------------------------------------------------------------------------------- |
| 0      | „Volvo twoich rodziców”         | Kod jest w całości twój. AI najwyżej podpowiada składnię.                                          |
| 1      | Tempomat, asystent pasa ruchu   | Zlecasz pojedyncze, wąskie zadania: „napisz test jednostkowy do tej funkcji”.                      |
| 2      | Autopilot na autostradzie       | Programujesz w parze z AI, w ciągłej rozmowie. Według autora tu jest 90% „AI-native” programistów. |
| 3      | Waymo z kierowcą bezpieczeństwa | Agent pisze, ty czytasz. „Twoje życie to diffy.” Prawie wszyscy zatrzymują się na tym poziomie.    |
| 4      | Robotaxi                        | Piszesz specyfikację, wychodzisz na kilka godzin, wracasz i sprawdzasz, czy testy przechodzą.      |
| 5      | Dark factory                    | Czarna skrzynka zamienia specyfikację w oprogramowanie. Człowiek nie jest potrzebny w pętli.       |

{% include figure.liquid path="assets/img/posts/ai-software-factories/levels-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks w sześciu kadrach: poziomy autonomii od pisania wszystkiego ręcznie do ciemnej fabryki, w której roboty pracują bez światła" zoomable=true %}

Sam Shapiro pisze, że prawie wszyscy zatrzymują się na poziomie 3. W praktyce większość zespołów jest na poziomie 2–3, a pojedyncze
procesy (aktualizacje zależności, migracje, poprawki lintera) przesuwa na poziom 4.
Poziom 5 to na razie domena eksperymentów i małych zespołów budujących od zera.

## Z czego składa się fabryka?

Nazwy produktów się zmieniają, ale architektura w opisach różnych firm jest zaskakująco podobna.
Da się ją narysować jako linię produkcyjną:

```text
 Wejście            Planowanie         Wykonanie             Weryfikacja           Wyjście
┌──────────┐      ┌───────────┐      ┌──────────────┐      ┌────────────────┐     ┌─────────┐
│ issue    │      │ spec      │      │ agent #1     │      │ testy, lint    │     │ PR +    │
│ błąd     │ ───► │ plan      │ ───► │ agent #2     │ ───► │ scenariusze    │ ──► │ dowody  │
│ feedback │      │ zadania   │      │ agent #N     │      │ review (AI/    │     │ (logi,  │
└──────────┘      └───────────┘      │ (sandboxy)   │      │ człowiek)      │     │ trace)  │
                                     └──────────────┘      └────────────────┘     └─────────┘
          ▲                                                         │
          └──────────────── informacja zwrotna, poprawki ◄──────────┘
```

Pod spodem jest warstwa „mediów”, bez której fabryka nie ruszy:

1. **Kontekst dla agentów.** Pliki takie jak [`AGENTS.md`](https://agents.md/) (albo `CLAUDE.md`)
   opisują, jak zbudować projekt, jak uruchomić testy, jakie są konwencje. To instrukcja stanowiskowa
   dla każdego nowego „pracownika”, który pojawia się w projekcie bez pamięci.
2. **Specyfikacje.** Zamiast promptu „dodaj logowanie przez Google” agent dostaje dokument
   z wymaganiami, kryteriami akceptacji i planem. To rdzeń _spec-driven development_ (o tym niżej).
3. **Decyzje architektoniczne (ADR-y).** Specyfikacja mówi, _co_ zbudować w tym zadaniu.
   ADR-y mówią, _w jakich granicach_ budujemy każde zadanie i _dlaczego_. Poświęcam im osobną sekcję.
4. **Izolacja.** Każdy agent pracuje w osobnym `git worktree`, kontenerze albo zdalnym sandboksie,
   żeby równoległe zadania nie deptały sobie po plikach i żeby agent nie miał dostępu do produkcji.
5. **Narzędzia i uprawnienia.** Dostęp do repozytorium, trackera, dokumentacji czy bazy testowej
   zwykle idzie przez [MCP](https://modelcontextprotocol.io/) (_Model Context Protocol_).
   Sekrety są wstrzykiwane centralnie, a nie wklejane do konfiguracji agenta.
6. **Weryfikacja.** Testy, statyczna analiza, skanery bezpieczeństwa, review przez drugi model
   i, w bardziej dojrzałych fabrykach, testy scenariuszowe na realistycznym środowisku.
7. **Obserwowalność i budżet.** Logi każdej sesji agenta, koszt w tokenach, limity na zespół.
   Bez tego nie wiesz ani _dlaczego_ agent coś zrobił, ani _ile_ to kosztowało.

### Jak to robi StrongDM

Opis StrongDM jest ciekawy, bo idzie najdalej i jest szczery co do problemów. Kilka pomysłów,
które warto znać, nawet jeśli nie zamierzasz wyłączać ludzi z review:

- **Scenariusze jako „zbiór holdout”.** Testy pisane przez agenta w tym samym repozytorium agent może
  „oszukać” (dopasować kod do testu, a nie do wymagań). StrongDM trzyma więc scenariusze
  end-to-end poza kodem, tak jak w uczeniu maszynowym trzyma się zbiór testowy z dala od treningu.
- **„Satysfakcja” zamiast zielonego/czerwonego.** Wynik to odsetek przebiegów, które
  prawdopodobnie spełniają oczekiwania użytkownika, a nie binarne „testy przeszły”.
- **Digital Twin Universe.** Behawioralne klony usług zewnętrznych (Okta, Jira, Slack, Google Docs
  i inne), na których agenci mogą bezpiecznie testować tysiące scenariuszy.
- **Koszt jako metryka.** W tekście pada prowokacyjna reguła: jeśli dziennie nie wydajesz
  przynajmniej 1000 dolarów na tokeny na jednego inżyniera, fabryka ma jeszcze pole do poprawy.
  To deklaracja filozofii, nie zmierzony wynik, ale dobrze pokazuje, że w fabryce zmienia się
  ekonomia: tańsze staje się generowanie kodu, droższa jego weryfikacja.

## Najważniejsze trendy 2026

### 1. Agenci przeszli „w tło”

Najbardziej widoczna zmiana roku: agent nie jest już okienkiem czatu w edytorze, tylko procesem,
który działa sam. Uruchamiasz go z issue, z komentarza w PR, z crona albo z pipeline'u CI,
a on wraca z gotowym pull requestem. Robią to narzędzia takie jak Claude Code, OpenAI Codex,
GitHub Copilot coding agent, Google Jules czy Devin, a duże firmy budują własne systemy na ich bazie.

Podsumowanie roku od [Latent Space](https://latent.space/p/top-5-ai-dev-trends-2026/) przytacza
deklaracje firm: wewnętrzny agent Rampa ma odpowiadać za około 75% scalonych PR-ów, a w Uberze
za ponad 70%. To liczby podawane przez same firmy, ale kierunek jest jasny.
Ten sam tekst zauważa jednak, że prawdziwa „ciemna fabryka” to wciąż przyszłość, a większość firm
prowadzi raczej **„dim factory”**: przyciemnioną fabrykę, w której człowiek wchodzi do pętli
w wybranych miejscach.

### 2. Wąskim gardłem stało się review

{% include figure.liquid path="assets/img/posts/ai-software-factories/bottleneck-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks: programista przy biurku pod wieżą pull requestów, a roboty dorzucają kolejne" zoomable=true %}

Gdy kod powstaje szybciej, niż ludzie zdążą go przeczytać, problem przesuwa się na weryfikację.
Latent Space cytuje dane LinearB (8,1 mln PR-ów): PR-y od agentów dłużej czekają na pierwsze
spojrzenie i rzadziej są scalane niż PR-y pisane przez ludzi. Faros AI raportuje gwałtowny
wzrost czasu review. Odpowiedzią branży są:

- **review przez AI jako pierwszy filtr** (drugi model szuka błędów, zanim spojrzy człowiek),
- **mniejsze, lepiej opisane PR-y** z dowodami: logiem testów, zrzutem ekranu, nagraniem,
- **ryzyko jako kryterium**: zmiana w dokumentacji przechodzi automatycznie,
  zmiana w module płatności zawsze trafia do człowieka.

Jeden z przewodników po fabrykach ujął to tak: większość zespołów przeskalowała agentów
piszących kod, a nie mechanizmy, które sprawdzają, czy kod działa.

### 3. Spec-driven development

Skoro agent robi to, co mu napiszesz, jakość wyniku zależy od jakości opisu. Stąd popularność
**spec-driven development**: najpierw specyfikacja (wymagania, kryteria akceptacji, ograniczenia),
potem plan techniczny, potem lista zadań, a dopiero na końcu kod. Specyfikacja żyje w repozytorium
obok kodu i jest wersjonowana.

Najpopularniejsze narzędzie z tej kategorii to [GitHub Spec Kit](https://github.com/github/spec-kit),
a podobny przepływ wbudowują w swoje IDE m.in. AWS Kiro. Nie jest to wielka rewolucja koncepcyjna,
tylko powrót do dobrze napisanego ticketu, z tą różnicą, że teraz ktoś (coś) naprawdę czyta go
od deski do deski.

### 4. Standardy: AGENTS.md, MCP, Skills

Rok 2026 to też porządkowanie ekosystemu. [MCP](https://modelcontextprotocol.io/) stał się
standardem podłączania narzędzi do agentów, [AGENTS.md](https://agents.md/) wspólnym formatem
instrukcji dla agentów w repozytorium, a „skills” (pakiety instrukcji i skryptów ładowane na żądanie)
sposobem na uczenie agenta procedur specyficznych dla firmy. Dzięki temu konfiguracja przestaje
być przywiązana do jednego dostawcy.

### 5. Bezpieczeństwo i koszty

Agent z dostępem do terminala, internetu i sekretów to nowa powierzchnia ataku. Prompt injection
przez treść issue, złośliwe zależności czy wyciek tokenów przestały być teorią, więc standardem
stało się uruchamianie agentów w sandboksach, z listą dozwolonych domen i minimalnymi uprawnieniami.

Drugi temat to pieniądze. Wydatki na tokeny na programistę wyraźnie rosną, a firmy zaczęły
wprowadzać limity na narzędzie i na osobę. Koszt sesji agenta to dziś normalna metryka,
tak jak czas trwania pipeline'u CI.

## Co mówią dane?

Tu warto zachować chłodną głowę, bo większość liczb krążących w internecie pochodzi od dostawców narzędzi.

- **METR (2025).** [Randomizowane badanie](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
  z doświadczonymi programistami open source wykazało, że z narzędziami AI z początku 2025 roku
  pracowali oni **wolniej**, choć sami byli przekonani, że szybciej. To badanie dotyczy starszych
  narzędzi i bardzo dojrzałych projektów, ale pokazuje, że subiektywne wrażenie przyspieszenia
  to słaby dowód.
- **DORA (2025).** Raport [DORA](https://dora.dev/) opisuje AI jako **wzmacniacz**: zespoły z dobrymi
  praktykami (małe zmiany, solidne testy, szybki feedback) zyskują, a w pozostałych AI przyspiesza
  również chaos. Raport łączył adopcję AI z większą przepustowością, ale też z mniejszą stabilnością wdrożeń.
- **Deklaracje firm.** „3–5× szybciej”, „75% PR-ów od agentów”, „inżynierowie nie piszą już kodu”.
  To mogą być prawdziwe historie, ale to nie są niezależne pomiary. Traktuję je jako sygnał kierunku,
  nie jako benchmark.

Mój wniosek: fabryka nie naprawi słabego procesu, tylko go przyspieszy. Jeśli dziś nie masz testów,
CI i code review, zacznij od nich, zanim dodasz pięciu agentów.

## ADR-y: pamięć decyzji dla agentów

Na co dzień pracuję głównie z ADR-ami i właśnie tej części najbardziej brakuje mi w większości
opisów software factories. Specyfikacje, testy i pipeline'y są omawiane szeroko, a to, _skąd agent ma
wiedzieć, dlaczego system wygląda tak, a nie inaczej_, zwykle pomija się milczeniem.

### Czym jest ADR?

**ADR** (_Architecture Decision Record_) to krótki dokument opisujący **jedną** istotną decyzję
architektoniczną: w jakim kontekście ją podjęto, co postanowiono i jakie są tego konsekwencje.
Format spopularyzował Michael Nygard w 2011 roku we wpisie
[_Documenting Architecture Decisions_](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).
Kilka zasad, które sprawiają, że to działa:

- ADR-y leżą **w repozytorium**, obok kodu, zwykle w `docs/adr/`, i są numerowane:
  `0001-uzywamy-postgresql.md`, `0002-...`.
- Każdy ma **status**: `Proposed`, `Accepted`, `Deprecated` albo `Superseded`.
- ADR jest **niezmienny**. Zmiana decyzji to nowy ADR, który _zastępuje_ stary
  (stary dostaje status `Superseded by ADR-0015`). Dzięki temu historia decyzji zostaje czytelna.
- Jest **krótki**. Jedna strona, nie dokumentacja architektury.

### Dlaczego w fabryce ADR-y są ważniejsze niż kiedykolwiek

**Kod pokazuje _co_, ADR pokazuje _dlaczego_.** Agent widzi cały kod, ale nie widzi rozmów,
po których zespół wybrał takie, a nie inne rozwiązanie. Bez tego chętnie „poprawi” świadomą decyzję:
zamieni ręcznie napisane zapytanie SQL na ORM, „bo tak czytelniej”, doda drugą bibliotekę
do obsługi dat albo przeniesie logikę tam, skąd ją celowo wyniesiono. Człowiek w zespole zapytałby
na Slacku. Agent zgadnie.

**Specyfikacja żyje krótko, ADR długo.** Spec dotyczy jednego zadania i po scaleniu PR-a jest
już historią. ADR obowiązuje przy każdym kolejnym zadaniu w danym obszarze. Najprościej rozdzielić
to tak:

| Artefakt     | Na jakie pytanie odpowiada        | Jak długo obowiązuje   |
| ------------ | --------------------------------- | ---------------------- |
| `AGENTS.md`  | Jak pracować w tym repozytorium?  | Cały czas              |
| ADR          | Dlaczego tak? Jakie są granice?   | Do zastąpienia nowym   |
| Specyfikacja | Co zbudować w tym zadaniu?        | Do scalenia PR-a       |
| Testy        | Czy to działa?                    | Tak długo jak kod      |

**Review na skalę.** Przy kilkudziesięciu PR-ach dziennie od agentów nikt nie pamięta wszystkich
decyzji. Za to agent-recenzent może dostać zaakceptowane ADR-y i sprawdzić każdy diff pod kątem
zgodności z nimi. Ludzki reviewer dostaje wtedy konkretną informację: „ten PR łamie ADR-0012”.

**Decyzje to dobre miejsce dla człowieka w pętli.** W „dim factory” trzeba zdecydować, gdzie
człowiek ma wchodzić do procesu. Czytanie każdego diffa nie skaluje się. Akceptowanie decyzji
architektonicznych skaluje się dużo lepiej, bo jest ich kilka w miesiącu, a nie kilkadziesiąt dziennie.

{% include figure.liquid path="assets/img/posts/ai-software-factories/adr-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks w dwóch kadrach: bez ADR-a robot chce zamienić kwoty na float, z ADR-em czyta decyzję ADR-0012 i rozumie, dlaczego kod wygląda tak, a nie inaczej" zoomable=true %}

### Przykładowy ADR

Format Nygarda (kontekst, decyzja, konsekwencje) wystarcza w zupełności. Przykład, który dobrze
pokazuje, po co agentowi taki dokument (temat liczb zmiennoprzecinkowych opisywałem
[w osobnym wpisie](/blog/2025/Floats-and-mystery-of-zero/)):

```markdown
# 12. Kwoty pieniężne jako Money w groszach

- Status: Accepted
- Data: 2026-10-14
- Zastępuje: ADR-0004

## Kontekst

W kodzie kwoty były trzymane raz jako float, raz jako string, raz jako DECIMAL.
Księgowość zgłosiła rozbieżności o 1 grosz przy sumowaniu VAT na fakturach.
Przyczyną były błędy zaokrągleń floatów.

## Decyzja

Wszystkie kwoty w domenie i w bazie przechowujemy jako liczby całkowite w groszach,
a w kodzie jako obiekty `Money` z biblioteki `moneyphp/money`.
VAT zaokrąglamy na poziomie pozycji faktury, metodą HALF_UP.

## Konsekwencje

- (+) Koniec z błędami zaokrągleń przy sumowaniu.
- (−) Istniejące kolumny trzeba zmigrować (osobne zadania).
- Nie używamy typu float do kwot, także w testach.
- Formatowanie do wyświetlenia („1 234,56 zł”) tylko w warstwie prezentacji:
  szablony Twig, eksporty CSV i PDF.
```

Dla agenta najcenniejsza jest ostatnia sekcja. Konsekwencje zapisane jako konkretne, sprawdzalne
reguły („nie używamy float do kwot”) agent stosuje i potrafi zweryfikować w review. Konsekwencje
w stylu „poprawi to jakość kodu” nie mówią mu nic.

### ADR-y w przepływie pracy fabryki

Tak może wyglądać pętla, w której ADR-y naprawdę pracują:

1. **`AGENTS.md` wskazuje ADR-y.** Agent wie, gdzie je znaleźć i że zaakceptowanych decyzji nie wolno
   łamać bez nowego ADR-a.
2. **Specyfikacja linkuje powiązane decyzje.** Sekcja „Powiązane decyzje: ADR-0012” oszczędza agentowi
   szukania i zmniejsza ryzyko, że przeoczy coś ważnego.
3. **Agent nie podejmuje decyzji po cichu.** Jeśli zadanie wymaga nowej decyzji (nowa zależność,
   nowy wzorzec, zmiana schematu), agent zatrzymuje się i zapisuje **szkic ADR-a** ze statusem `Proposed`
   i rozważonymi opcjami. Pisanie takich szkiców to zresztą coś, w czym modele są naprawdę dobre.
4. **Status `Accepted` ustawia człowiek.** To jedyna reguła, której nie warto automatyzować.
5. **Agent-recenzent sprawdza zgodność.** W CI albo lokalnie, przed review człowieka:

```bash
git diff origin/master...HEAD > pr.diff
claude -p "Przeczytaj ADR-y ze statusem Accepted w docs/adr/ oraz diff z pliku pr.diff. \
Wypisz każde miejsce, w którym zmiana łamie albo obchodzi zaakceptowaną decyzję \
(numer ADR, plik, linia, uzasadnienie). Jeśli zmiana wymaga nowej decyzji, \
zaproponuj szkic ADR ze statusem Proposed. Jeśli nie ma naruszeń, napisz tylko: OK."
```

6. **Zmiana decyzji to nowy ADR.** Stary dostaje status `Superseded`, a agent przy następnym zadaniu
   czyta już aktualną wersję.

### Pułapki

- **Nieaktualny ADR jest gorszy niż brak ADR-a.** Człowiek wie, że „tego już nikt nie przestrzega”.
  Agent będzie się go trzymał co do joty. Statusy muszą odpowiadać rzeczywistości.
- **ADR jako esej.** Pięć stron kontekstu nie przeczyta ani człowiek, ani (uważnie) agent.
  Jedna decyzja, jedna strona, konkretne konsekwencje.
- **Za dużo ADR-ów w kontekście.** Przy kilkudziesięciu decyzjach utrzymuj indeks
  (`docs/adr/README.md` z numerem, tytułem, statusem i obszarem) i każ agentowi czytać tylko te,
  które dotyczą zmienianego modułu.
- **Agent akceptujący własne decyzje.** Jeśli agent może sam zmienić `Proposed` na `Accepted`,
  ADR-y przestają być kontrolą, a stają się dziennikiem. Wymuś to regułą w `CODEOWNERS`
  dla katalogu `docs/adr/`.

### Narzędzia

Wystarczy zwykły katalog z plikami Markdown, ale są narzędzia, które pomagają:

- [adr-tools](https://github.com/npryce/adr-tools): skrypty powłoki, `adr init docs/adr`,
  `adr new "Tytuł decyzji"`, `adr new -s 4 "Nowa decyzja"` (zastępuje ADR-0004),
- [MADR](https://adr.github.io/madr/): rozbudowany szablon z sekcją rozważanych opcji
  i ich zalet oraz wad,
- [Log4brains](https://github.com/thomvaill/log4brains): generuje z ADR-ów przeglądalną stronę,
- [adr.github.io](https://adr.github.io/): zbiór szablonów, narzędzi i materiałów o ADR-ach.

## Jak zbudować małą fabrykę u siebie

Nie trzeba platformy enterprise, żeby spróbować. Poniżej minimalna wersja dla jednego repozytorium,
którą da się postawić w popołudnie. Przykłady używają Claude Code, ale ten sam schemat działa
z Codexem czy innymi agentami CLI.

### Krok 1: instrukcja stanowiskowa (`AGENTS.md`)

Agent zaczyna każdą sesję bez pamięci, więc musi gdzieś przeczytać, jak pracować z projektem.
Krótko i konkretnie:

```markdown
# AGENTS.md

## Build & test

- Instalacja: `composer install`
- Testy: `vendor/bin/phpunit`
- Statyczna analiza: `vendor/bin/phpstan analyse --level=8`

## Zasady

- Każda zmiana musi mieć test. Nie usuwaj ani nie wyłączaj istniejących testów.
- Nie modyfikuj plików w `migrations/` bez wyraźnego polecenia.
- Commity po angielsku, w trybie rozkazującym ("Add ...", "Fix ...").

## Architektura

- Decyzje architektoniczne są w `docs/adr/` (indeks: `docs/adr/README.md`).
- Przed zmianą w danym module przeczytaj dotyczące go ADR-y ze statusem Accepted.
- Nie łam zaakceptowanej decyzji. Jeśli zadanie tego wymaga, przerwij pracę
  i zapisz szkic nowego ADR-a ze statusem Proposed. Nigdy nie ustawiaj statusu Accepted.

## Definition of Done

Testy i PHPStan przechodzą lokalnie, opis PR zawiera: co, dlaczego, jak sprawdzono.
```

Najczęstszy błąd to pisanie tu eseju. Liczą się polecenia, które da się uruchomić, i zakazy,
które chronią przed typowymi szkodami.

### Krok 2: katalog decyzji (`docs/adr/`)

Załóż katalog ADR-ów i zapisz w nich te decyzje, które agent najczęściej mógłby „poprawić”:
wybór bazy, sposób przechowywania kwot, podział na moduły, zasady obsługi błędów.
Nie musisz odtwarzać całej historii projektu. Pięć dobrze napisanych ADR-ów daje więcej niż pięćdziesiąt
byle jakich.

```bash
adr init docs/adr
adr new "Kwoty pieniężne jako Money w groszach"
```

Szczegóły, format i przykład opisałem [wyżej](#adr-y-pamięć-decyzji-dla-agentów).

### Krok 3: specyfikacja zamiast promptu

Zamiast „zrób eksport do CSV” zapisz zadanie w repozytorium, np. `specs/042-csv-export.md`:

```markdown
# Eksport zamówień do CSV

## Cel

Księgowość potrzebuje miesięcznego eksportu zamówień bez ręcznego kopiowania z panelu.

## Kryteria akceptacji

- [ ] Endpoint `GET /admin/orders/export?month=2026-11` zwraca plik CSV (UTF-8 z BOM).
- [ ] Kolumny: numer, data, klient, kwota netto, VAT, kwota brutto.
- [ ] Dostęp tylko dla roli `ROLE_ACCOUNTING`, inni dostają 403.
- [ ] Miesiąc bez zamówień zwraca plik z samym nagłówkiem.

## Powiązane decyzje

- ADR-0012: kwoty jako `Money` w groszach, formatowanie tylko w eksporcie.

## Poza zakresem

Inne formaty niż CSV, filtrowanie po kliencie.
```

Kryteria akceptacji to jednocześnie lista kontrolna dla agenta i dla osoby robiącej review.
Sekcja „powiązane decyzje” kieruje agenta do właściwych ADR-ów, a „poza zakresem” chroni przed agentem, który „przy okazji” przepisze pół modułu.

### Krok 4: równoległe stanowiska (`git worktree`)

Każdy agent dostaje osobny katalog roboczy na osobnej gałęzi. Worktree dzielą historię gita,
więc są lekkie i nie trzeba klonować repozytorium kilka razy:

```bash
git worktree add ../shop-042 -b feature/042-csv-export
git worktree add ../shop-043 -b feature/043-invoice-pdf
git worktree list
```

Po scaleniu gałęzi sprzątasz: `git worktree remove ../shop-042`.

### Krok 5: agent w trybie bez interakcji

Agenta CLI można uruchomić „headless”, bez rozmowy, tylko z zadaniem do wykonania.
Prosty skrypt, który odpala jednego agenta na każdą specyfikację:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

# Użycie: ./factory.sh specs/042-csv-export.md specs/043-invoice-pdf.md
for spec in "$@"; do
  name=$(basename "$spec" .md)
  dir="../shop-$name"
  log="$PWD/agent-$name.log"   # log poza worktree, żeby nie trafił do commita

  git worktree add "$dir" -b "agent/$name"

  (
    cd "$dir"
    claude -p "Zaimplementuj specyfikację z pliku $spec zgodnie z AGENTS.md \
i zaakceptowanymi ADR-ami z docs/adr/. Gdy testy i PHPStan przechodzą, zrób commit i opisz w podsumowaniu, \
które kryteria akceptacji spełniłeś i jak to sprawdziłeś." \
      > "$log" 2>&1
  ) &
done

wait
echo "Gotowe. Sprawdź logi agent-*.log i gałęzie agent/*."
```

Przed uruchomieniem czegoś takiego ustal uprawnienia agenta: jakie polecenia może wykonywać
bez pytania (w Claude Code służy do tego `--allowedTools` albo plik `.claude/settings.json`), do jakich katalogów pisać, i najlepiej uruchamiaj go w kontenerze bez sekretów produkcyjnych.
Agent w trybie bez interakcji nie ma kogo zapytać, czy może coś usunąć.

### Krok 6: bramki jakości w CI

To najważniejszy krok i jednocześnie ten, który zespoły najczęściej pomijają.
Agent _twierdzi_, że testy przechodzą. CI to _sprawdza_. Minimalny zestaw bramek
na każdym PR, niezależnie od tego, kto go napisał:

- testy i statyczna analiza,
- sprawdzenie, że nie ubyło testów i nie spadło pokrycie,
- skaner sekretów i zależności,
- automatyczne review przez model (jako pierwszy filtr, nie ostatni),
- sprawdzenie zgodności z zaakceptowanymi ADR-ami (agent-recenzent z sekcji o ADR-ach),
- reguła w `CODEOWNERS` dla wrażliwych katalogów (w tym `docs/adr/`), która wymusza akceptację człowieka.

Gdy to działa, możesz stopniowo podnosić poziom autonomii: najpierw agent robi aktualizacje
zależności i poprawki lintera, potem małe funkcje ze specyfikacji, a dopiero później większe zadania.

### Krok 7: mierz, zanim ogłosisz sukces

Zanim powiesz zespołowi, że „AI przyspieszyło nas trzykrotnie”, zbierz przez kilka tygodni:

- czas od otwarcia do scalenia PR (dla agentów i dla ludzi osobno),
- odsetek PR-ów od agentów, które zostały odrzucone albo wymagały poprawek,
- liczbę incydentów i rollbacków,
- koszt tokenów na scalony PR.

Jeśli PR-y od agentów rosną, ale równie szybko rośnie kolejka review i liczba poprawek,
fabryka produkuje głównie pracę dla ludzi.

## Co się zmienia w pracy programisty?

Najczęściej powtarzana teza 2026 roku: programista przesuwa się z pisania kodu w stronę
**definiowania intencji i weryfikacji**. W praktyce oznacza to więcej czasu na:

- rozbijanie problemu na zadania, które da się jednoznacznie opisać i sprawdzić,
- pisanie specyfikacji i kryteriów akceptacji,
- podejmowanie i spisywanie decyzji architektonicznych w ADR-ach,
- projektowanie testów i środowisk testowych, którym można ufać,
- czytanie diffów i ocenę ryzyka,
- utrzymanie „fabryki”: instrukcji, uprawnień, pipeline'ów.

Jest też ciemna strona. Badania z 2026 roku (np. [_(Im)Paired Programming_](https://arxiv.org/abs/2607.26375)) sygnalizują, że intensywne korzystanie z agentów
może osłabiać rozumienie kodu przez ludzi, którzy go utrzymują. Kod, którego nikt nie rozumie,
to dług, który ktoś kiedyś spłaci, zwykle o trzeciej w nocy podczas incydentu.
Dlatego nawet w mocno zautomatyzowanym zespole warto, żeby ktoś naprawdę znał kluczowe moduły.

## Od czego zacząć czytanie

- Dan Shapiro, [_The Five Levels_](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/):
  krótki tekst, który daje wspólny język do rozmowy o autonomii.
- StrongDM, [_Software Factories And The Agentic Moment_](https://factory.strongdm.ai/):
  najbardziej radykalny opis działającej fabryki, ze scenariuszami i cyfrowymi bliźniakami.
- [awesome-software-factories](https://github.com/varun1505/awesome-software-factories):
  katalog narzędzi open source, raportów z wdrożeń i esejów.
- Latent Space, [_Top 5 AI Software Development Trends of 2026_](https://latent.space/p/top-5-ai-dev-trends-2026/):
  podsumowanie roku z dużą liczbą danych (pamiętaj, że to dane z drugiej ręki).
- [GitHub Spec Kit](https://github.com/github/spec-kit): praktyczny start ze spec-driven development.
- Michael Nygard, [_Documenting Architecture Decisions_](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions):
  tekst, od którego zaczęły się ADR-y. Krótki i wciąż aktualny.
- [DORA](https://dora.dev/) i [METR](https://metr.org/): niezależne badania, które warto czytać
  jako przeciwwagę dla materiałów marketingowych.

## Podsumowanie

1. **Software factory to proces, nie narzędzie.** Jeden agent w terminalu to dopiero stanowisko pracy.
2. **Większość zespołów jest na poziomie 2–3** w skali Shapiro. „Dark factory” to wciąż eksperyment.
3. **Wąskim gardłem jest weryfikacja**, nie generowanie kodu. Inwestuj w testy, CI i review.
4. **Specyfikacja to nowy prompt.** Kryteria akceptacji i sekcja „poza zakresem” robią ogromną różnicę.
5. **ADR-y to pamięć fabryki.** Agent widzi kod, ale nie widzi, _dlaczego_ tak wygląda.
   Krótkie, aktualne ADR-y z konkretnymi konsekwencjami, a status `Accepted` zawsze od człowieka.
6. **`AGENTS.md`, ADR-y, worktree, tryb headless i bramki w CI** wystarczą, żeby zbudować małą fabrykę.
7. **Izoluj agentów** i dawaj im minimalne uprawnienia. Agent bez nadzoru to też potencjalny wektor ataku.
8. **Mierz własne dane**, zamiast wierzyć w „3–5×” z materiałów reklamowych.
