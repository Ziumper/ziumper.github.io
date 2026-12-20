---
layout: post
title: "🧐 Liczby zmiennoprzecinkowe i tajemnica -0.0 - Przegląd PHP #5"
date: 2025-09-18
tags: php
description: "Czy wiesz, że w PHP istnieje ujemne zero? Ten post to podróż przez świat ujemnych zer, dzielenia przez nieskończoność i tego, czemu w Twoim kodzie i tak możesz spokojnie pisać == 0.0."
thumbnail: assets/img/posts/floats-negative-zero/thumbnail.svg
giscus_comments: true
---

{% include figure.liquid path="assets/img/posts/floats-negative-zero/banner.svg" class="img-fluid rounded z-depth-1" alt="Ilustracja: ciemna brama lochu ze świecącym napisem -0.0" zoomable=true %}

Tak, serio. `-0.0` i `0.0` to dwie różne reprezentacje bajtowe w standardzie [IEEE 754](https://pl.wikipedia.org/wiki/IEEE_754) – ale w praktyce… PHP i tak je traktuje tak samo.

Miałem taki kod:

```php
public function getPercentage(): int
{
    // epsilon, aby uniknąć dzielenia przez zero
    if (abs($this->limitPrice) < 1e-8) {
        return 0;
    }

    return min(100, (int) round(($this->totalCartPrice / $this->limitPrice) * 100));
}
```

I zacząłem się zastanawiać:

- Czy mogę po prostu porównać `$this->limitPrice == 0.0`?
- A co jeśli `limitPrice` = `-0.0`? 🤯

---

## 🔬 Analiza

### 1️⃣ IEEE 754 i -0.0

W standardzie liczb zmiennoprzecinkowych istnieje **dodatnie zero (0.0)** i **ujemne zero (-0.0)**.  
Na poziomie bajtów to dwie różne wartości:

- `0.0` → `0x0000000000000000`
- `-0.0` → `0x8000000000000000`

Czyli tak, binarnie to nie to samo.

---

### 2️⃣ Co na to PHP?

Porównajmy:

```php
var_dump(0.0 == -0.0);   // true
var_dump(0.0 === -0.0);  // true
```

✅ PHP traktuje te dwie wartości jako równe zarówno w porównaniu luźnym (`==`), jak i ścisłym (`===`).

Ale uwaga: od PHP 8 zwykłe dzielenie przez zero (`/`) rzuca wyjątek `DivisionByZeroError`, niezależnie od znaku zera:

```php
var_dump(1 / 0.0);  // DivisionByZeroError: Division by zero
var_dump(1 / -0.0); // DivisionByZeroError: Division by zero
```

Różnicę widać dopiero przy funkcji [`fdiv()`](https://www.php.net/manual/en/function.fdiv.php), która dzieli zgodnie z IEEE 754
i zamiast rzucać wyjątek zwraca nieskończoność:

```php
var_dump(fdiv(1, 0.0));  // float(INF)
var_dump(fdiv(1, -0.0)); // float(-INF)
```

➡️ Przy dzieleniu przez `fdiv()` widać różnicę – znak zera wpływa na wynik (`+∞` vs `-∞`).

---

### 3️⃣ Czy to ma znaczenie w moim przypadku?

W moim kodzie `limitPrice` ma **maksymalnie 4 miejsca po przecinku**, pochodzi z bazy danych lub prostych operacji.  
Nie mam tu ujemnych zer z kosmosu.  
W praktyce mogę spokojnie napisać:

```php
if ($this->limitPrice == 0.0) {
    return 0;
}
```

I wszystko działa jak należy.  
Epsilon (`1e-8`) nie jest potrzebny, bo nie mam problemów z błędami zaokrągleń na poziomie 17 miejsc po przecinku.

---

{% include figure.liquid path="assets/img/posts/floats-negative-zero/comic-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks w dwóch kadrach: drzwi 0.0 i -0.0 wyglądają tak samo i === zwraca true; po otwarciu przez fdiv za pierwszymi jest plus nieskończoność, a za drugimi ciemna minus nieskończoność, w którą wpada programista" zoomable=true %}

## 🛠 Bonus: Jak wykryć -0.0 (dla nerdów)

Jeżeli jednak z jakiegoś powodu **musisz wiedzieć, czy to -0.0**, oto trik:

```php
function isNegativeZero(float $x): bool {
    return $x === 0.0 && fdiv(1, $x) === -INF;
}

var_dump(isNegativeZero(0.0));  // false
var_dump(isNegativeZero(-0.0)); // true
```

Tak, trzeba podzielić przez zero, żeby to wykryć. 🧪 Tylko przez `fdiv()`, bo zwykłe `1 / $x` rzuciłoby `DivisionByZeroError`.

---

## ✅ Wniosek

- Tak, -0.0 i 0.0 to różne bajty.
- PHP traktuje je jako równe (`==`, `===`).
- Możesz śmiało pisać `== 0.0` w porównaniach.
- Zwykłe dzielenie (`/`) przez 0.0 i -0.0 rzuca `DivisionByZeroError`, więc przed dzieleniem trzeba sprawdzić, czy dzielnik nie jest zerem.
- Różne nieskończoności (INF vs -INF) zwraca tylko `fdiv()` – jeśli z niej korzystasz, a znak nie ma znaczenia, warto użyć `abs()`.

---

## 🎉 Podsumowanie

Udało mi się uprościć kod i **zamiast epsilonów** mam po prostu:

```php
public function getPercentage(): int
{
    return $this->limitPrice ? min(100, (int) round(($this->totalCartPrice / $this->limitPrice) * 100)) : 0;
}
```

Czytelniej, prościej i dalej bezpiecznie.  
A fakt, że -0.0 istnieje, zostawiam jako ciekawostkę, którą można zaimponować znajomym programistom przy kawie. ☕️😎

PS: Jeżeli zależy Ci na użyciu epsilona, to znacznie lepiej użyć tej stałej:

```php
PHP_FLOAT_EPSILON
```
