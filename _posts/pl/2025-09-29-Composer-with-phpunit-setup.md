---
layout: post
title: "W końcu dobrze napisane testy z odpowiednią strukturą ładowania Composer"
date: 2025-09-29
tags: php composer phpunit
description: "Ten wpis wyjaśnia, jak zorganizować projekt oparty na Composerze z zależnościami PHPUnit, aby nie ładować przypadków testowych do classmapy, oraz opisuje wnioski, które wyciągnąłem w trakcie pracy."
thumbnail: assets/img/posts/composer-autoload-dev/thumbnail.svg
giscus_comments: true
---

{% include figure.liquid path="assets/img/posts/composer-autoload-dev/banner.svg" class="img-fluid rounded z-depth-1" alt="Ilustracja: dyrygent prowadzi nuty src/, tests/ i vendor/" zoomable=true %}

Potykałem się, czołgałem po ziemi, mając źle skonfigurowany projekt, nad którym powinienem był pracować.
I wtedy zrozumiałem, jak powinienem uporządkować sposób ładowania klas.

Oto, co miałem wcześniej w moim projekcie:

```json
{
  "autoload": {
    "psr-4": {
      "Ziumper\\App\\": "src/",
      "Ziumper\\App\\": "tests/"
    }
  }
}
```

Ale w ten sposób wszystkie moje klasy były ładowane do mapy autoload Composera. Wiedziałem, że
musi być na to lepszy sposób. I oto co odkryłem:

```json
{
  "autoload": {
    "psr-4": {
      "Ziumper\\App\\": "src/"
    }
  },
  "autoload-dev": {
    "psr-4": {
      "Ziumper\\App\\": "tests/"
    }
  }
}
```

{% include figure.liquid path="assets/img/posts/composer-autoload-dev/comic-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks w dwóch kadrach: na scenie produkcji obok muzyków src/ grają też perkusiści tests/; po przeniesieniu ich do autoload-dev grają tylko w sali prób, a na scenie zostaje src/ z opcją --no-dev" zoomable=true %}

W międzyczasie napotkałem kilka poważnych problemów — nie mogłem zadeklarować traitów w folderze testów,
a kopiowanie i wklejanie całego tego kodu było bardzo frustrujące. W końcu przeszedłem do kolejnej wersji. Nie była ona idealna,
ale działa dla podstawowych aplikacji. Musiałem wziąć poprawkę na to, że np. w Shopware autoloading działa inaczej i musiałem napisać własny mechanizm ładowania
z bootstraperem.

```json
{
  "autoload": {
    "psr-4": {
      "Ziumper\\App\\": "src"
    },
    "exclude-from-classmap": ["tests"]
  },
  "autoload-dev": {
    "psr-4": {
      "Ziumper\\App\\Tests\\Utils\\": "tests/utils",
      "Ziumper\\App\\Tests\\Unit\\": "tests/unit",
      "Ziumper\\App\\Tests\\Integration\\": "tests/integration"
    }
  }
}
```

Jak to działa:

- wszystkie deklaracje przechowywane są w folderze src, a te używane w testach (np. bazowe przypadki testowe, traity, data providery itd.) w folderze tests\utils,
- testy integracyjne i jednostkowe korzystają z odniesień do src i wszystko działa bardzo sprawnie,
- `exclude-from-classmap` to coś w rodzaju strażnika, który pilnuje, aby kod testowy nie został przypadkowo załadowany do produkcyjnego środowiska.
- PSR-4 autoloader Composera ładuje klasy w locie po namespace → folder → filename.
- PHPUnit korzysta z autoloadera, więc klasy są widoczne w testach.
- exclude-from-classmap = chroni produkcję przed ładowaniem klas testowych, nie blokuje testów
- nie ma potrzeby pisania wielu skryptów do ładowania klas PHP

Proces ładowania klas może się różnić w zależności od użytego frameworka czy zasad. Np. w Shopware pluginy nie ładują klas Utils, co można naprawić, dodając własny bootstraper.
