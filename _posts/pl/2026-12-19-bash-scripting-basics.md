---
layout: post
title: "Bash od podstaw: skrypty powłoki, różnice między sh i bash oraz bezpieczne wdrożenia"
date: 2026-12-19
tags: bash shell linux devops deployment
description: "Praktyczne wprowadzenie do pisania skryptów w bashu: składnia, cytowanie, obsługa błędów, różnice między sh, dash i bash oraz skrypt wdrożeniowy z blokadą, healthcheckiem i automatycznym rollbackiem."
thumbnail: assets/img/posts/bash-scripting-basics/thumbnail.svg
giscus_comments: true
toc:
  sidebar: left
---

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/banner.svg" class="img-fluid rounded z-depth-1" alt="Ilustracja: terminal z ./deploy.sh i set -Eeuo pipefail oraz programista z robotem" zoomable=true %}

Prędzej czy później każdy programista trafia na skrypt powłoki: `deploy.sh` w repozytorium,
`entrypoint.sh` w obrazie Dockera, krok w pipeline CI, zadanie w cronie. Takie skrypty zwykle
„po prostu działają”, dopóki ktoś nie uruchomi ich na innym systemie, w innej powłoce
albo z nazwą pliku zawierającą spację.

W tym poście zebrałem podstawy, które moim zdaniem trzeba znać, żeby pisać skrypty świadomie:

- czym jest POSIX i czym różnią się `sh`, `dash` i `bash` (i dlaczego ma to znaczenie przy wdrożeniach),
- składnia: zmienne, cytowanie, warunki, pętle, funkcje,
- obsługa błędów (`set -euo pipefail`, `trap`) i jej pułapki,
- kompletny skrypt wdrożeniowy z blokadą, healthcheckiem i automatycznym rollbackiem,
- narzędzia i książki, od których warto zacząć.

Wszystkie przykłady uruchomiłem w bashu 5.2, w `dash` (to on jest `/bin/sh` na Debianie i Ubuntu)
oraz w BusyBox `ash` z obrazu Alpine, a skrypty sprawdziłem [ShellCheckiem](https://www.shellcheck.net/).

## Czym jest POSIX?

W tym poście często pojawia się słowo **POSIX**, więc zacznijmy od niego.

**POSIX** (_Portable Operating System Interface_) to rodzina standardów, które opisują, jak ma
się zachowywać system uniksopodobny. Chodzi o to, żeby program napisany na jeden taki system
dał się uruchomić na innym bez przepisywania. Pierwsza wersja ukazała się w 1988 roku jako
standard IEEE 1003.1, a dziś rozwija go wspólnie [Austin Group](https://www.opengroup.org/austin/)
(IEEE, The Open Group i ISO). Najnowsze wydanie to POSIX.1-2024.

Standard opisuje m.in.:

- **interfejs dla programów w C**: funkcje systemowe, takie jak `open()`, `fork()` czy `rename()`,
- **język powłoki**: składnię skryptów, czyli zmienne, `if`, `case`, pętle, potoki i przekierowania,
- **narzędzia wiersza poleceń**: jakie opcje mają mieć `ls`, `grep`, `sed`, `awk`, `find`, `test` i inne,
- **środowisko**: zmienne takie jak `PATH` czy `HOME`, strukturę katalogów, sygnały.

POSIX to **specyfikacja, a nie program**. Nie da się „zainstalować POSIX-a”. Można za to napisać
powłokę zgodną z POSIX (jak `dash`) albo powłokę, która spełnia standard i dodaje coś od siebie
(jak `bash`). Linux w praktyce jest w dużej mierze zgodny z POSIX, choć większość dystrybucji
nie ma formalnego certyfikatu. macOS jest certyfikowanym Uniksem.

Dla skryptów wniosek jest prosty. Skrypt, który korzysta tylko z tego, co opisuje standard,
zadziała w każdej zgodnej powłoce: w dashu na Debianie, w ash na Alpine, w bashu, w zsh i na
macOS. Gdy sięgasz po rozszerzenia konkretnej powłoki, przywiązujesz skrypt właśnie do niej.

## Powłoka, sh, bash, dash. O co chodzi?

**Powłoka** (ang. _shell_) to program, który czyta polecenia i je wykonuje. Jest ich kilka:

| Powłoka         | Co to jest                                                                                                                                  | Gdzie ją spotkasz                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `sh`            | Kiedyś konkretny program (powłoka Bourne'a z 1979 r.), dziś nazwa języka opisanego w POSIX. `/bin/sh` to zwykle dowiązanie do innej powłoki | Wszędzie: cron, `Dockerfile` (`RUN`), `Makefile`, `system()` w C i PHP |
| `dash`          | Mała, szybka powłoka zgodna z POSIX                                                                                                         | `/bin/sh` w Debianie i Ubuntu                                          |
| `ash` (BusyBox) | Minimalna powłoka POSIX                                                                                                                     | `/bin/sh` w Alpine Linux (popularne obrazy Dockera)                    |
| `bash`          | Powłoka GNU, nadzbiór `sh` z wieloma rozszerzeniami (tablice, `[[ ]]`, `local`, …)                                                          | Domyślna powłoka interaktywna w większości dystrybucji                 |
| `zsh`           | Rozbudowana powłoka interaktywna                                                                                                            | Domyślna w macOS (bash w macOS to stara wersja 3.2)                    |

Kluczowa obserwacja: **`/bin/sh` to nie bash**. Na moim Ubuntu wygląda to tak:

```text
$ ls -l /bin/sh
lrwxrwxrwx 1 root root 4 /bin/sh -> dash
```

Ubuntu przełączyło `/bin/sh` z basha na dasha już w wersji 6.10, głównie ze względu na szybkość
startu systemu ([Ubuntu: Dash as /bin/sh](https://blueprints.launchpad.net/ubuntu/+spec/dash-as-bin-sh)). W Alpine nie ma basha
wcale, dopóki go nie doinstalujesz (`apk add bash`).

### Dlaczego to ma znaczenie?

Bo skrypt napisany „pod basha”, ale z nagłówkiem `#!/bin/sh`, zadziała na Twoim laptopie
(jeśli `/bin/sh` to bash, np. w Fedorze) i wysypie się na serwerze lub w kontenerze. Przykład:

```sh
#!/bin/sh
name="świat"
if [[ $name == ś* ]]; then echo "zaczyna się od ś"; fi
arr=(a b c); echo "${arr[1]}"
echo "${name^^}"
```

```text
$ bash bashisms.sh
zaczyna się od ś
b
ŚWIAT

$ dash bashisms.sh
bashisms.sh: 3: [[: not found
bashisms.sh: 4: Syntax error: "(" unexpected
```

Zwróć uwagę na linię 3. Dash nie zna `[[`, więc potraktował je jak nazwę polecenia, którego nie ma.
Zgłosił „not found”, uznał warunek za fałszywy i **poszedł dalej**. Zatrzymał go dopiero błąd
składni w linii 4. W skrypcie wdrożeniowym taki błąd w warunku może po cichu sprawić, że wykona się
nie ta gałąź, co trzeba.

Takie konstrukcje, które działają tylko w bashu, nazywa się **bashizmami** (ang. _bashisms_).

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/bashism-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks w dwóch kadrach: skrypt z #!/bin/sh i [[ ]] na Ubuntu trafia do dasha, który nie zna [[ ]] i zwraca błąd not found; z #!/usr/bin/env bash ten sam skrypt działa" zoomable=true %}

### Bashizmy i ich odpowiedniki w POSIX sh

| Bash                        | POSIX sh                                                             |
| --------------------------- | -------------------------------------------------------------------- |
| `[[ $a == b* ]]`            | `case $a in b*) ... ;; esac`                                         |
| `[[ -n $x && -f $f ]]`      | `[ -n "$x" ] && [ -f "$f" ]`                                         |
| `arr=(a b c)`, `${arr[1]}`  | brak tablic; `set -- a b c` i `"$2"`                                 |
| `function f { ... }`        | `f() { ... }`                                                        |
| `local x=1`                 | brak w standardzie (dash i ash je obsługują)                         |
| `echo -e "a\tb"`            | `printf 'a\tb\n'`                                                    |
| `${var^^}` (wielkie litery) | `printf` przekazany do `tr '[:lower:]' '[:upper:]'` (przykład niżej) |
| `source plik`               | `. plik`                                                             |
| `$(< plik)`                 | `$(cat plik)`                                                        |
| `{1..5}`                    | pętla `while` z licznikiem (`seq` też nie jest w POSIX)              |
| `cmd &> plik`               | `cmd > plik 2>&1`                                                    |
| `read -p "Pytanie: " x`     | `printf 'Pytanie: '; read -r x`                                      |
| `set -o pipefail`           | w POSIX dopiero od wydania 2024; `dash` 0.5.12 z Ubuntu go nie zna   |

Ta sama logika w wersji przenośnej. Zamieniłem „świat” na „swiat”, bo `tr` z GNU coreutils
nie obsługuje znaków wielobajtowych (np. polskich liter) i „ś” nie zamieniłoby się na „Ś”:

```sh
#!/bin/sh
name="swiat"
case $name in s*) echo "zaczyna się od s" ;; esac
set -- a b c; echo "$2"
printf '%s\n' "$name" | tr '[:lower:]' '[:upper:]'
```

Osobna uwaga o `echo`: jego zachowanie różni się między powłokami. Bash bez opcji `-e` nie
zamienia `\t` na tabulator, a dash robi to zawsze (i nie zna `-e`, więc wypisałby je jako tekst).
`printf` działa wszędzie tak samo, dlatego w skryptach lepiej używać właśnie jego.

```text
$ bash -c 'echo "a\tb"'
a\tb
$ dash -c 'echo "a\tb"'
a	b
```

### Którą powłokę wybrać?

Moja praktyczna zasada:

- **`#!/bin/sh` + czysty POSIX**, gdy skrypt ma działać wszędzie: `entrypoint.sh` w obrazach
  Alpine i innych minimalnych obrazach, skrypty instalacyjne (`curl ... | sh`), hooki pakietów.
- **`#!/usr/bin/env bash`**, gdy kontrolujesz środowisko (serwer, CI, narzędzia deweloperskie)
  i chcesz korzystać z tablic, `[[ ]]` czy `pipefail`. `env` znajdzie basha w `PATH`,
  co ma znaczenie np. na macOS z bashem z Homebrew albo na NixOS.
- **Nigdy** bashizmów pod nagłówkiem `#!/bin/sh`.

[Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html) idzie dalej:
w projektach Google bash to jedyna dozwolona powłoka dla plików wykonywalnych, a skrypt dłuższy niż ok. 100 linii
albo z rozbudowaną logiką warto przepisać na Pythona lub inny „prawdziwy” język. To dobra rada.
Shell świetnie skleja inne programy, ale słabo nadaje się do przetwarzania danych.

## Pierwszy skrypt

```bash
#!/usr/bin/env bash
# hello.sh - pierwszy skrypt
echo "Cześć, $USER! Dziś jest $(date +%A)."
```

Pierwsza linia to **shebang**. Mówi systemowi, którym interpreterem uruchomić plik.
Skrypt można uruchomić na trzy sposoby i każdy działa trochę inaczej:

```bash
chmod +x hello.sh
./hello.sh        # użyje interpretera z shebanga, w nowym procesie
bash hello.sh     # wymusza basha, shebang jest ignorowany
source hello.sh   # (lub ". hello.sh") wykonuje w BIEŻĄCEJ powłoce
```

Ten ostatni sposób jest ważny: `source` nie tworzy nowego procesu, więc zmienne i `cd` ze skryptu
zostają w Twojej sesji. Tak ładuje się np. pliki `.env` czy `~/.bashrc`. Uwaga też na
`sh deploy.sh`. To uruchamia skrypt w `/bin/sh` (na Ubuntu w `dash`), nawet jeśli shebang mówi `bash`.

## Zmienne i cytowanie

```bash
name="Tomasz"          # bez spacji wokół "="!
greeting="Cześć, $name"
today=$(date +%F)      # podstawienie wyniku polecenia
count=$((2 + 3))       # arytmetyka

echo "$greeting, dziś jest $today, wynik: $count"
```

**Najważniejsza zasada pisania skryptów: cytuj zmienne.** Bez cudzysłowów powłoka dzieli wartość na słowa
po spacjach i rozwija wzorce typu `*`:

```bash
file="raport roczny.txt"
touch "$file"

rm $file      # źle: próbuje usunąć "raport" i "roczny.txt"
rm "$file"    # dobrze
```

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/quoting-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks w dwóch kadrach: rm $file bez cudzysłowów tnie nazwę raport roczny.txt nożyczkami na dwa pliki; z rm '$file' w cudzysłowach nazwa zostaje w całości" zoomable=true %}

Cudzysłowy podwójne rozwijają zmienne, pojedyncze nie:

```bash
echo "Użytkownik: $USER"   # Użytkownik: tomasz
echo 'Użytkownik: $USER'   # Użytkownik: $USER
```

### Rozwijanie parametrów

To jedna z najbardziej przydatnych rzeczy w skryptach wdrożeniowych. Pozwala na wartości
domyślne i walidację bez `if`-ów. Wszystkie poniższe formy są w POSIX, więc działają też w `sh`:

```bash
env="${APP_ENV:-production}"     # wartość domyślna, gdy zmienna pusta/nieustawiona
: "${DB_HOST:?Brak DB_HOST}"     # przerwij skrypt z komunikatem, gdy brak zmiennej

path="/var/www/app/release.tar.gz"
echo "${path##*/}"    # release.tar.gz  (usuń najdłuższy prefiks do "/", czyli basename)
echo "${path%/*}"     # /var/www/app    (usuń najkrótszy sufiks od "/", czyli dirname)
echo "${path%.tar.gz}" # /var/www/app/release
echo "${#path}"       # długość napisu
```

Dwukropek na początku linii z `:?` to wbudowane polecenie, które nic nie robi. Potrzebujemy go
tylko po to, żeby powłoka rozwinęła wyrażenie `${DB_HOST:?...}`, a przy pustej zmiennej przerwała
skrypt z podanym komunikatem.

### Parametry skryptu

```bash
#!/usr/bin/env bash
echo "Nazwa skryptu: $0"
echo "Pierwszy argument: $1"
echo "Liczba argumentów: $#"
echo "Wszystkie argumenty: $*"
echo "Kod wyjścia ostatniego polecenia: $?"
echo "PID tego skryptu: $$"
```

Przekazując argumenty dalej, zawsze pisz `"$@"` (w cudzysłowie). Każdy argument zostaje wtedy
osobnym słowem, nawet jeśli zawiera spacje.

## Kod wyjścia, czyli jak polecenia mówią „udało się”

Każde polecenie kończy się kodem wyjścia: `0` oznacza sukces, cokolwiek innego to błąd.
Na tym opiera się cała logika warunkowa w powłoce:

```bash
if grep -q "ERROR" app.log; then
  echo "Są błędy w logach"
fi

mkdir -p build && echo "Katalog gotowy"   # wykonaj drugie, jeśli pierwsze się udało
ping -c1 example.com || echo "Brak sieci"  # wykonaj drugie, jeśli pierwsze się NIE udało
```

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/exit-codes-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks: teleturniej echo $?, w którym polecenia true, false, grep -q i curl -f podnoszą tabliczki z kodami 0, 1, 1 i 22, a prowadzący przypomina, że 0 oznacza sukces" zoomable=true %}

## Warunki: `[ ]`, `[[ ]]` i `case`

`[` to tak naprawdę polecenie (inna nazwa polecenia `test`), dlatego wymaga spacji wokół
nawiasów i cudzysłowów wokół zmiennych.
`[[ ]]` to słowo kluczowe basha. Jest bezpieczniejsze (nie dzieli słów, obsługuje `&&`, `||`,
wzorce i wyrażenia regularne), ale nie istnieje w POSIX sh.

```bash
# POSIX - działa wszędzie
if [ -f "$config" ] && [ "$env" = "production" ]; then
  echo "Konfiguracja produkcyjna"
fi

# bash
if [[ -f $config && $env == prod* ]]; then
  echo "Konfiguracja produkcyjna"
fi

if [[ $version =~ ^v([0-9]+)\.([0-9]+)$ ]]; then
  echo "major=${BASH_REMATCH[1]} minor=${BASH_REMATCH[2]}"
fi
```

Najczęściej używane testy:

| Test      | Znaczenie                            |
| --------- | ------------------------------------ |
| `-f plik` | istnieje i jest zwykłym plikiem      |
| `-d kat`  | istnieje i jest katalogiem           |
| `-x plik` | jest wykonywalny                     |
| `-z "$s"` | napis jest pusty                     |
| `-n "$s"` | napis nie jest pusty                 |
| `a = b`   | napisy równe (w `[ ]` jedno `=`)     |
| `a -eq b` | liczby równe (`-ne -lt -le -gt -ge`) |

Do wybierania jednej z wielu opcji idealny jest `case` (i jest przenośny):

```bash
case $1 in
  start)   start_app ;;
  stop)    stop_app ;;
  restart) stop_app; start_app ;;
  *)       echo "Użycie: $0 {start|stop|restart}" >&2; exit 2 ;;
esac
```

## Pętle

```bash
for server in web1 web2 web3; do
  echo "Wdrażam na $server"
done

for file in ./logs/*.log; do
  [ -e "$file" ] || continue   # gdy brak plików, wzorzec zostaje dosłownym "*.log"
  gzip "$file"
done

for ((i = 1; i <= 3; i++)); do   # składnia w stylu C, tylko bash
  echo "Próba $i"
done
```

Czytanie pliku linia po linii. Tu łatwo o błąd, więc zapamiętaj ten wzorzec:

```bash
while IFS= read -r line; do
  echo "Serwer: $line"
done < servers.txt
```

`IFS=` zachowuje spacje na początku i końcu linii, a `-r` wyłącza interpretację `\`.
**Nie** iteruj po wyniku `ls` (`for f in $(ls)`). Psuje się na nazwach ze spacjami.

## Funkcje

```bash
log() {
  printf '[%s] %s\n' "$(date '+%F %T')" "$*" >&2
}

backup_db() {
  local db=$1
  local target="/backups/${db}_$(date +%F).sql.gz"
  log "Backup bazy $db do $target"
  pg_dump "$db" | gzip > "$target"
}

backup_db shop
```

Kilka zasad:

- Funkcje przyjmują argumenty tak jak skrypt: `$1`, `$2`, `"$@"`.
- `local` ogranicza zmienną do funkcji. Bez niego każda zmienna jest globalna.
- `return` zwraca tylko **kod wyjścia** (0–255). Wynik „zwracasz” przez `echo`
  i przechwytujesz `$(funkcja)`.
- Logi wypisuj na **stderr** (`>&2`), a dane na stdout. Wtedy `wynik=$(funkcja)`
  nie złapie przy okazji komunikatów.

## Tablice (tylko bash)

```bash
servers=("web1" "web2" "db 1")
servers+=("web3")

echo "Liczba serwerów: ${#servers[@]}"
for s in "${servers[@]}"; do   # "${arr[@]}" w cudzysłowie: "db 1" zostaje jednym elementem
  echo "-> $s"
done

declare -A ports=([web]=80 [api]=8080)   # tablica asocjacyjna (bash 4+)
echo "API słucha na ${ports[api]}"
```

Tablice to dobry sposób na bezpieczne budowanie poleceń z opcjami:

```bash
rsync_opts=(-az --delete --exclude ".git")
[[ $DRY_RUN == true ]] && rsync_opts+=(--dry-run)
rsync "${rsync_opts[@]}" ./build/ "deploy@server:/srv/app/"
```

## Obsługa błędów: tryb „strict”

Domyślnie bash **ignoruje błędy** i wykonuje kolejne polecenia. W skrypcie wdrożeniowym
to przepis na katastrofę:

```bash
cd /srv/app/releases/nowa-wersja   # katalog nie istnieje → błąd, ale lecimy dalej...
rm -rf ./*                          # ...i kasujemy zawartość bieżącego katalogu
```

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/bash-strict-mode-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks w dwóch kadrach: bez set -e robot po błędzie cd i tak uruchamia rm -rf ./* i kasuje pliki, a programista krzyczy; z set -Eeuo pipefail skrypt przerywa się po pierwszym błędzie, robot mówi stop, a programista oddycha z ulgą" zoomable=true %}

Dlatego prawie każdy skrypt zaczynam od:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
```

| Opcja         | Działanie                                                                  |
| ------------- | -------------------------------------------------------------------------- |
| `-e`          | zakończ skrypt, gdy polecenie zwróci błąd                                  |
| `-u`          | błąd przy użyciu nieustawionej zmiennej (literówka w nazwie nie przejdzie) |
| `-o pipefail` | potok zwraca błąd, jeśli **którekolwiek** polecenie w nim zawiedzie        |
| `-E`          | pułapka `ERR` działa także wewnątrz funkcji                                |

Bez `pipefail` potok `pg_dump shop | gzip > backup.gz` „się udaje”, nawet gdy `pg_dump` padnie.
Liczy się tylko kod ostatniego polecenia (`gzip`). Dostajesz pusty backup i zero ostrzeżeń.

### Pułapki `set -e`, o których warto wiedzieć

`set -e` to nie magiczna tarcza. Sprawdziłem to na prostym skrypcie:

```bash
#!/usr/bin/env bash
set -euo pipefail

f() { false; echo "nadal działam w f"; }
if f; then echo "f zwróciło sukces"; fi

local_test() { local out=$(false); echo "local maskuje błąd: out='$out'"; }
local_test
```

```text
nadal działam w f
f zwróciło sukces
local maskuje błąd: out=''
```

1. **W warunku (`if`, `&&`, `||`, `!`) `set -e` jest wyłączone**, także wewnątrz funkcji wywołanej
   w tym warunku. `false` w środku `f` niczego nie przerwało, a `if` zobaczył kod ostatniego
   polecenia (`echo`), czyli sukces.
2. **`local x=$(polecenie)` ukrywa błąd**, bo kod wyjścia pochodzi z `local`, a nie z polecenia.
   Rozdzielaj deklarację i przypisanie: `local out; out=$(polecenie)`.
3. W bashu polecenia wewnątrz `$(...)` domyślnie nie dziedziczą `-e`. Przy `out=$(false; echo ok)`
   błąd `false` przejdzie niezauważony, a `out` będzie równe `ok`. Pomaga `shopt -s inherit_errexit`
   (bash 4.4+).

Wniosek: tryb strict to siatka bezpieczeństwa, a nie zastępstwo dla jawnego sprawdzania błędów
w miejscach, które naprawdę się liczą.

### `trap`, czyli sprzątanie po sobie

`trap` wykonuje kod, gdy skrypt dostanie sygnał lub się kończy:

```bash
tmp_dir=$(mktemp -d)
trap 'rm -rf -- "$tmp_dir"' EXIT   # wykona się zawsze: przy sukcesie, błędzie i Ctrl+C

curl -fsSL "$url" -o "$tmp_dir/app.tar.gz"
# ...
```

Najważniejsze pułapki:

- `EXIT`: przy każdym zakończeniu skryptu (także przez `exit` i błąd z `set -e`),
- `ERR`: gdy polecenie zwróci błąd (dobre do logowania numeru linii),
- `INT`, `TERM`: Ctrl+C i polecenie zatrzymania (np. `kill`).

Uwaga na różnicę między powłokami: bash uruchamia pułapkę `EXIT` także po Ctrl+C i `kill`, ale
dash już nie. W skrypcie POSIX dopisz więc osobno `trap 'exit 1' INT TERM`, żeby sprzątanie
zawsze się wykonało.

Jedna rzecz, która mnie samego złapała przy pisaniu przykładu do tego posta:
**`exit 1` nie odpala pułapki `ERR`**, bo `exit` to nie „nieudane polecenie”. Jeśli rollback
wdrożenia siedzi w `trap ... ERR`, a błąd zgłaszasz funkcją `die() { ...; exit 1; }`,
to rollback się **nie wykona**. Logikę sprzątania i wycofywania zmian umieszczaj w `EXIT`.

## Bash w praktyce wdrożeniowej

Teraz połączmy wszystko w skrypt, który mógłby wdrażać aplikację na serwer. Wykorzystuje on
popularny wzorzec **release + symlink**:

```text
/srv/myapp/
├── current -> releases/20261219113421   # serwer WWW wskazuje na ten link
└── releases/
    ├── 20261219113420
    └── 20261219113421
```

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/deploy-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks w trzech kadrach: drugi robot czeka pod drzwiami zamkniętymi przez flock, robot lekarz robi healthcheck chorego serwera z kodem 503, a rollback przestawia drogowskaz current z powrotem na poprzednie wydanie" zoomable=true %}

Każde wdrożenie trafia do nowego katalogu, a na końcu przełączamy dowiązanie `current`.
Powrót do poprzedniej wersji to tylko przestawienie linku z powrotem.

Co ma robić skrypt:

1. Nie pozwolić na dwa równoległe wdrożenia (blokada `flock`).
2. Rozpakować paczkę do nowego katalogu.
3. Przełączyć symlink.
4. Sprawdzić, czy aplikacja odpowiada (healthcheck z ponawianiem).
5. Jeśli coś pójdzie nie tak: **automatycznie wrócić** do poprzedniej wersji.
6. Usunąć stare wersje, zostawiając kilka ostatnich.
7. Mieć tryb `-n` (dry-run), który tylko pokazuje, co zostałoby zrobione.

```bash
#!/usr/bin/env bash
#
# deploy.sh - wdraża paczkę aplikacji metodą "release + symlink".
# Użycie: ./deploy.sh [-n] <ścieżka-do-paczki.tar.gz>

set -Eeuo pipefail
shopt -s inherit_errexit

readonly APP_DIR="${APP_DIR:-/srv/myapp}"
readonly RELEASES_DIR="$APP_DIR/releases"
readonly CURRENT_LINK="$APP_DIR/current"
readonly KEEP_RELEASES="${KEEP_RELEASES:-5}"
readonly HEALTHCHECK_CMD="${HEALTHCHECK_CMD:-curl -fsS http://localhost:8080/health}"
readonly LOCK_FILE="${LOCK_FILE:-/tmp/myapp-deploy.lock}"

DRY_RUN=false
NEW_RELEASE=""
PREVIOUS_RELEASE=""

log()  { printf '[%s] %s\n' "$(date '+%F %T')" "$*" >&2; }
die()  { log "BŁĄD: $*"; exit 1; }

run() {
  if [[ $DRY_RUN == true ]]; then
    log "(dry-run) $*"
  else
    "$@"
  fi
}

usage() {
  cat >&2 <<USAGE
Użycie: ${0##*/} [-n] <paczka.tar.gz>
  -n   dry-run: tylko pokaż, co zostałoby zrobione
USAGE
  exit 2
}

DEPLOY_DONE=false

on_error() {
  log "Polecenie nie powiodło się w linii $1 (kod $2)"
}

on_exit() {
  local exit_code=$?
  if [[ $exit_code -ne 0 && $DEPLOY_DONE == false && $DRY_RUN == false ]]; then
    if [[ -n $PREVIOUS_RELEASE ]]; then
      log "Przywracam poprzednią wersję: $PREVIOUS_RELEASE"
      ln -sfn "$PREVIOUS_RELEASE" "$CURRENT_LINK"
    fi
    if [[ -n $NEW_RELEASE && -d $NEW_RELEASE ]]; then
      rm -rf -- "$NEW_RELEASE"
    fi
  fi
  exit "$exit_code"
}

trap 'on_error $LINENO $?' ERR
trap on_exit EXIT

healthcheck() {
  local attempt
  for attempt in {1..5}; do
    if $HEALTHCHECK_CMD >/dev/null 2>&1; then
      log "Healthcheck OK (próba $attempt)"
      return 0
    fi
    log "Healthcheck nieudany (próba $attempt), czekam..."
    sleep 2
  done
  return 1
}

cleanup_old_releases() {
  local old
  # Nazwy katalogów to znaczniki czasu, więc sortowanie po nazwie = po dacie.
  # Pomijamy KEEP_RELEASES najnowszych.
  find "$RELEASES_DIR" -mindepth 1 -maxdepth 1 -type d | sort -r |
    tail -n +"$((KEEP_RELEASES + 1))" |
    while IFS= read -r old; do
      log "Usuwam stary release: $old"
      run rm -rf -- "$old"
    done
}

main() {
  while getopts ':n' opt; do
    case $opt in
      n) DRY_RUN=true ;;
      *) usage ;;
    esac
  done
  shift $((OPTIND - 1))
  [[ $# -eq 1 ]] || usage

  local package=$1
  [[ -f $package ]] || die "Nie znaleziono paczki: $package"

  # Jedno wdrożenie naraz: deskryptor 9 trzyma blokadę do końca skryptu
  exec 9>"$LOCK_FILE"
  flock -n 9 || die "Inne wdrożenie jest w toku"

  local timestamp
  timestamp=$(date '+%Y%m%d%H%M%S')
  NEW_RELEASE="$RELEASES_DIR/$timestamp"

  if [[ -L $CURRENT_LINK ]]; then
    PREVIOUS_RELEASE=$(readlink -f "$CURRENT_LINK")
  fi

  log "Rozpakowuję $package do $NEW_RELEASE"
  run mkdir -p "$NEW_RELEASE"
  run tar -xzf "$package" -C "$NEW_RELEASE"

  log "Przełączam symlink $CURRENT_LINK"
  run ln -sfn "$NEW_RELEASE" "$CURRENT_LINK"

  if [[ $DRY_RUN == false ]]; then
    healthcheck || die "Aplikacja nie odpowiada po wdrożeniu"
  fi

  DEPLOY_DONE=true
  cleanup_old_releases
  log "Wdrożono: $NEW_RELEASE"
}

main "$@"
```

### Co tu się dzieje i dlaczego

- **Konfiguracja przez zmienne środowiskowe z wartościami domyślnymi**
  (`${APP_DIR:-/srv/myapp}`). Ten sam skrypt działa lokalnie, na stagingu i na produkcji,
  a `readonly` chroni przed przypadkowym nadpisaniem.
- **`main "$@"` na końcu pliku.** Bash czyta skrypt w trakcie wykonania. Jeśli ktoś podmieni
  plik w trakcie działania (np. `git pull` w katalogu ze skryptem), skrypt może wykonać
  „pół starej, pół nowej” wersji. Gdy cała logika siedzi w funkcjach, bash najpierw wczytuje
  wszystkie definicje i dopiero potem je wywołuje.
- **`flock`**: `exec 9>plik` otwiera deskryptor, a `flock -n 9` próbuje go zablokować bez czekania.
  Blokada znika sama, gdy proces się kończy, nawet jeśli zostanie zabity.
  Drugie wdrożenie uruchomione w tym samym czasie od razu kończy się błędem.
- **`ln -sfn`** podmienia istniejący symlink (`-f`) i nie wchodzi do katalogu,
  na który wskazuje (`-n`). Bez `-n` nowy link wylądowałby _wewnątrz_ starego katalogu.
  Pod spodem `ln` usuwa stary link i tworzy nowy, więc przez ułamek sekundy linku nie ma.
  Jeśli potrzebujesz w pełni atomowej podmiany, stwórz link tymczasowy i przenieś go:
  `ln -sfn "$NEW_RELEASE" current.tmp && mv -T current.tmp current`. `mv` to jedno wywołanie
  `rename(2)`, które podmienia link w jednym kroku.
- **Rollback w `trap ... EXIT`**, a nie w `ERR`. Jak pisałem wyżej, `die` kończy skrypt
  przez `exit 1`, które `ERR` by przegapiło. Flaga `DEPLOY_DONE` pilnuje, żeby rollback nie
  zadziałał po udanym wdrożeniu (np. gdyby błąd wystąpił dopiero przy sprzątaniu).
- **Healthcheck z ponawianiem.** Aplikacja potrzebuje chwili na start, więc jedna nieudana
  próba to jeszcze nie powód do paniki. `$HEALTHCHECK_CMD` celowo nie ma tu cudzysłowów: dzięki temu
  powłoka dzieli napis na polecenie i argumenty. To uproszczenie działa dla prostych poleceń
  i jest świadomym wyjątkiem od zasady cytowania.
- **`run`** opakowuje polecenia zmieniające system. W trybie `-n` tylko je wypisuje.
- **`getopts`** to wbudowany i przenośny parser opcji.

Tak wygląda wdrożenie z nieudanym healthcheckiem:

```text
$ HEALTHCHECK_CMD=false ./deploy.sh app.tar.gz
[2026-12-19 11:34:23] Rozpakowuję app.tar.gz do /srv/myapp/releases/20261219113423
[2026-12-19 11:34:23] Przełączam symlink /srv/myapp/current
[2026-12-19 11:34:23] Healthcheck nieudany (próba 1), czekam...
...
[2026-12-19 11:34:33] BŁĄD: Aplikacja nie odpowiada po wdrożeniu
[2026-12-19 11:34:33] Przywracam poprzednią wersję: /srv/myapp/releases/20261219113421
```

A tak przy uszkodzonej paczce. Tu zadziałał `set -e` i pułapka `ERR` z numerem linii.
Linia 27 to `"$@"` wewnątrz funkcji `run`, bo to właśnie tam faktycznie wykonał się `tar`:

```text
tar: Error is not recoverable: exiting now
[2026-12-19 11:34:33] Polecenie nie powiodło się w linii 27 (kod 2)
[2026-12-19 11:34:33] Przywracam poprzednią wersję: /srv/myapp/releases/20261219113421
```

Przyznaję, że pierwsza wersja tego skryptu miała dwa błędy, które wyszły dopiero w testach.
Rollback był w `trap ERR` (więc się nie wykonywał). Do tego stare wersje wybierałem przez
`ls -t`, czyli po dacie modyfikacji. Tyle że `tar` przy rozpakowaniu ustawia katalogowi datę
zapisaną w archiwum, czyli datę zbudowania paczki. „Najstarszy” okazywał się więc właśnie
wdrożony katalog i skrypt go kasował. Morał: **skrypty wdrożeniowe
też trzeba testować**, najlepiej na sztucznym katalogu z podmienionym `HEALTHCHECK_CMD`.

### Idempotentność

Dobry skrypt wdrożeniowy można bezpiecznie uruchomić kilka razy z rzędu. Kilka nawyków,
które w tym pomagają:

```bash
mkdir -p "$dir"                        # nie wywali się, gdy katalog istnieje
ln -sfn "$target" "$link"              # nadpisze istniejący link
rm -f -- "$file"                       # nie wywali się, gdy pliku nie ma
grep -qxF "$line" "$file" || echo "$line" >> "$file"   # dopisz linię tylko raz
id deploy &>/dev/null || useradd --system deploy        # utwórz użytkownika, jeśli brak
```

## Gdzie spotkasz sh, a gdzie bash przy wdrożeniach

To miejsce, w którym różnice między powłokami najczęściej dają o sobie znać.

### Docker: `entrypoint.sh` w czystym POSIX sh

Obrazy oparte na Alpine nie mają basha, a instrukcja `RUN` w `Dockerfile` domyślnie
używa `/bin/sh -c`. Dlatego skrypty startowe kontenerów warto pisać przenośnie:

```sh
#!/bin/sh
# entrypoint.sh - POSIX sh, działa w Alpine (BusyBox ash), Debianie (dash) i wszędzie indziej
set -eu

: "${APP_ENV:=production}"
: "${DATABASE_URL:?Zmienna DATABASE_URL jest wymagana}"

log() { printf '[entrypoint] %s\n' "$*" >&2; }

wait_for() {
  # POSIX nie ma "local", więc to zmienne globalne; nazwy dobieraj ostrożnie
  host=$1 port=$2 tries=0
  until nc -z "$host" "$port" 2>/dev/null; do
    tries=$((tries + 1))
    if [ "$tries" -ge 30 ]; then
      log "Usługa $host:$port nie odpowiada"
      return 1
    fi
    sleep 1
  done
}

log "Środowisko: $APP_ENV"

if [ "${RUN_MIGRATIONS:-false}" = "true" ]; then
  log "Uruchamiam migracje"
  ./bin/migrate
fi

# exec zastępuje powłokę procesem aplikacji: sygnały (SIGTERM) trafią prosto do niej
exec "$@"
```

Najważniejsza linia to `exec "$@"`. Bez `exec` procesem PID 1 w kontenerze zostaje powłoka,
a ona nie przekazuje `SIGTERM` do aplikacji. `docker stop` czeka wtedy 10 sekund i zabija
kontener siłą, bez czystego zamknięcia połączeń. Funkcję `wait_for` możesz wywołać np. jako
`wait_for db 5432` przed migracjami.

Jeśli w `Dockerfile` potrzebujesz basha (np. dla `pipefail` w `RUN curl ... | tar ...`),
ustaw go jawnie:

```dockerfile
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
RUN curl -fsSL https://example.com/tool.tar.gz | tar -xz -C /usr/local/bin
```

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/alpine-entrypoint-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks w dwóch kadrach: kontener Alpine z entrypoint.sh zaczynającym się od #!/bin/bash nie startuje, bo nie ma basha; z #!/bin/sh robot ash uruchamia serwer" zoomable=true %}

### GitHub Actions

Krok `run:` na runnerach Linux bez podanej powłoki uruchamia się jako `bash -e {0}`, czyli
**bez `pipefail`**. Dopiero jawne `shell: bash` daje
`bash --noprofile --norc -eo pipefail {0}`
([dokumentacja runnera](https://github.com/actions/runner/blob/main/docs/adrs/0277-run-action-shell-options.md)).
Najprościej ustawić to raz dla całego workflow:

```yaml
defaults:
  run:
    shell: bash

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/deploy.sh -n build/app.tar.gz
```

### Makefile i cron

- **`make`** wykonuje każdą linię receptury w `/bin/sh`, a każdą w **osobnej** powłoce.
  `cd` w jednej linii nie działa w następnej. Basha włączysz przez `SHELL := /bin/bash`,
  a `.SHELLFLAGS := -eu -o pipefail -c` doda tryb strict.
- **`cron`** używa `/bin/sh` i bardzo okrojonego `PATH`. W skryptach uruchamianych z crona
  podawaj pełne ścieżki lub ustaw `PATH` na początku. Pamiętaj też, że `%` w crontabie
  ma specjalne znaczenie i trzeba go poprzedzić `\`.

## Narzędzia, które warto mieć

- **[ShellCheck](https://www.shellcheck.net/)**: linter, który wyłapuje niecytowane zmienne,
  bashizmy w `#!/bin/sh` i dziesiątki innych pułapek. Każdy komunikat (`SC2086` itd.) ma
  stronę z wyjaśnieniem na wiki. Zainstalujesz go z repozytorium dystrybucji albo uruchomisz
  bez instalacji:

  ```bash
  docker run --rm -v "$PWD":/mnt koalaman/shellcheck:stable deploy.sh
  ```

  Dla `bashisms.sh` z początku posta ShellCheck od razu pokazuje problem:

  ```text
  In bashisms.sh line 3:
  if [[ $name == ś* ]]; then echo "zaczyna się od ś"; fi
     ^---------------^ SC3010 (warning): In POSIX sh, [[ ]] is undefined.
  ```

- **`checkbashisms`** (pakiet `devscripts` w Debianie/Ubuntu) szuka bashizmów w skryptach `#!/bin/sh`.
- **[shfmt](https://github.com/mvdan/sh)** formatuje skrypty (jak Prettier dla shella).
- **`bash -n skrypt.sh`** sprawdza składnię bez uruchamiania.
- **`bash -x skrypt.sh`** (albo `set -x` w środku) wypisuje każde polecenie przed wykonaniem.
  To podstawowe narzędzie do debugowania. Czytelniejsze wyjście daje
  `export PS4='+ ${BASH_SOURCE}:${LINENO}: '`.
- **Test w dash**: `dash skrypt.sh` to najszybszy sposób, żeby sprawdzić przenośność.
  `bash --posix` to za mało, bo nie zgłasza większości bashizmów.

## Książki i źródła

Gdy szukałem materiałów do tego posta, najbardziej przydatne okazały się:

**Darmowe, online:**

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/): oficjalna dokumentacja,
  w tym [lista różnic względem powłoki Bourne'a](https://www.gnu.org/software/bash/manual/html_node/Major-Differences-From-The-Bourne-Shell.html).
- [BashGuide i BashFAQ na Wooledge Wiki](https://mywiki.wooledge.org/BashGuide): moim zdaniem
  najlepsze darmowe źródło. Wiki ma też [listę bashizmów i ich odpowiedników](https://mywiki.wooledge.org/Bashism)
  oraz [BashPitfalls](https://mywiki.wooledge.org/BashPitfalls).
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html): konwencje
  i wskazówki, kiedy shell przestaje być dobrym wyborem.
- [Specyfikacja POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html):
  gdy chcesz wiedzieć, co _na pewno_ zadziała w `sh`.
- [The Linux Command Line](https://linuxcommand.org/tlcl.php) (William Shotts): darmowa książka
  w PDF, idealna na start. Prowadzi od podstaw terminala do pisania skryptów.

**Książki po polsku (Helion):**

- [„bash. Receptury”](https://helion.pl/ksiazki/bash-receptury-carl-albing-jp-vossen-cameron-newham,bashre.htm)
  (Carl Albing, JP Vossen, Cameron Newham): zbiór gotowych rozwiązań typowych problemów, „cookbook”.
  Polskie wydanie jest z 2008 roku. Nowsze, 2. wydanie oryginału (_bash Cookbook_, 2017) jest
  dostępne tylko po angielsku.
- [„Bash. Praktyczne skrypty”](https://helion.pl/ksiazki/bash-praktyczne-skrypty-mateusz-lach,bashps.htm)
  (Mateusz Lach): polski autor, nacisk na praktykę.
- [„Linux. Zostań mistrzem skryptów powłoki”](https://helion.pl/ksiazki/linux-zostan-mistrzem-skryptow-powloki-najlepszy-przewodnik-z-ktorym-zoptymalizujesz-zautomatyzu-donald-a-tevault,lizomi.htm)
  (Donald A. Tevault): nowsza pozycja, omawia też inne powłoki niż bash.

**Po angielsku:**

- [_bash Idioms_](https://helion.pl/ksiazki/bash-idioms-carl-albing-jp-vossen,e_2qmy.htm) (Carl Albing, JP Vossen, O'Reilly 2022): krótka książka o pisaniu czytelnego
  i idiomatycznego basha. Dobra jako „drugi krok” po podstawach.
- _Classic Shell Scripting_ (Arnold Robbins, Nelson Beebe, O'Reilly): klasyka o przenośnym
  pisaniu skryptów i narzędziach Uniksa (wydana po polsku jako „Programowanie skryptów powłoki”).
  Jest starsza niż bash 4 i 5, więc nowszych funkcji tam nie znajdziesz.
- _Linux Command Line and Shell Scripting Bible_ (Richard Blum, Christine Bresnahan, Wiley):
  obszerne kompendium, bardziej do sięgania w razie potrzeby niż do czytania od deski do deski.

Przy wyborze książki zwróć uwagę na rok wydania. Część klasycznych pozycji powstała przed
bashem 4, więc nie znajdziesz w nich np. tablic asocjacyjnych.

## Podsumowanie

Ściągawka na koniec:

1. **`/bin/sh` to nie bash.** Używasz bashizmów? Pisz `#!/usr/bin/env bash`.
   Celujesz w Alpine czy skrypt instalacyjny? Pisz czysty POSIX i testuj w `dash`.
2. **Cytuj zmienne**: `"$var"`, `"$@"`, `"${arr[@]}"`.
3. **`set -Eeuo pipefail`** na start, ale pamiętaj o jego dziurach (`if f`, `local x=$(...)`).
4. **Sprzątanie i rollback w `trap ... EXIT`**, logowanie w `trap ... ERR`.
5. **Skrypty wdrożeniowe**: blokada (`flock`), wersje w osobnych katalogach + symlink,
   healthcheck, dry-run, idempotentne polecenia, logika w funkcjach i `main "$@"` na końcu.
6. **`exec "$@"`** w `entrypoint.sh`.
7. **ShellCheck** w edytorze i w CI.
8. Skrypt rośnie powyżej ~100 linii albo zaczyna przetwarzać dane? Rozważ Pythona.
