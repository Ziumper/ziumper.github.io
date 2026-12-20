---
layout: post
title: "Wykorzystanie array_map() w codziennym życiu programisty - Przegląd PHP #7"
date: 2025-09-30
tags: php
description: "Tym razem postanowiłem przyjrzeć się najczęstszym wykorzystaniom array_map w moim codziennym kodzie."
thumbnail: assets/img/posts/php-array-map/thumbnail.svg
giscus_comments: true
---

{% include figure.liquid path="assets/img/posts/php-array-map/banner.svg" class="img-fluid rounded z-depth-1" alt="Ilustracja: mapa skarbów z wyspą, ścieżką i czerwonym X" zoomable=true %}

Artykuł nie będzie zbyt długi, ale na pewno będzie na tyle użyteczny, że może komuś posłużyć jako dobry odnośnik do przyszłych decyzji.
Czy warto użyć `array_map`? Zdecydowanie tak, jeżeli musimy wykonać pewne operacje mutacji na poszczególnych elementach.
Może to być na przykład:

- budowanie podtablic z różnych wartości

```php
php > var_dump(array_map(static fn ($value) => ['numeric_string' => $value], ['zero','one','two','three']));
array(4) {
  [0]=>
  array(1) {
    ["numeric_string"]=>
    string(4) "zero"
  }
  [1]=>
  array(1) {
    ["numeric_string"]=>
    string(3) "one"
  }
  [2]=>
  array(1) {
    ["numeric_string"]=>
    string(3) "two"
  }
  [3]=>
  array(1) {
    ["numeric_string"]=>
    string(5) "three"
  }
}
```

- wyciągnięcie wartości z innej tablicy i zamiana ich na coś innego

```php
$ids = array_map(static fn ($id) => ['id' => $id], array_values($ids));
```

- zwrócenie nowej listy ze zmienionymi wartościami, bez modyfikowania starej listy

```php
$newArray = array_map(static fn ($item) => str_replace('"','""',$item), $oldArray);
```

Przykłady można mnożyć, ale najwięcej użytecznych przykładów można znaleźć tu: [link do dokumentacji PHP](https://www.php.net/manual/en/function.array-map.php)

{% include figure.liquid path="assets/img/posts/php-array-map/comic-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks: skrzynie 'zero', 'one' i 'two' przechodzą przez maszynę array_map i wychodzą jako nowe paczki, a stara tablica zostaje nietknięta" zoomable=true %}
