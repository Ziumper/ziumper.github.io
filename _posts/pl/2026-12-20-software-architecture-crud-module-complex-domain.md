---
layout: post
title: "Jaką architekturę wybrać? CRUD, moduł modularnego monolitu i złożona domena"
date: 2026-12-20
tags: architecture ddd php software-engineering
description: "Przegląd architektur oprogramowania (warstwowa, Vertical Slice, heksagonalna, Clean, CQRS, Event Sourcing) i ich zastosowanie w trzech typowych przypadkach: prostym CRUD-zie, module modularnego monolitu i złożonej domenie biznesowej. Z przykładami w PHP."
thumbnail: assets/img/posts/software-architecture/thumbnail.svg
giscus_comments: true
toc:
  sidebar: left
---

Jaką architekturę wybrać dla nowej części systemu? Odpowiedź „to zależy” jest prawdziwa,
ale niewiele pomaga. W tym poście pokazuję, od czego to zależy, na trzech typowych przypadkach:
prostym CRUD-zie, module modularnego monolitu i złożonej domenie biznesowej.

Znajomość nazw wzorców to dopiero początek. Najważniejsze jest **dopasowanie architektury do problemu**,
bo nie każda część systemu potrzebuje tego samego podejścia.

{% include figure.liquid path="assets/img/posts/software-architecture/hero-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks: programista mówi „To zależy!”, robot pyta „Od czego?!”, a obok stoją trzy drzwi: CRUD (warstwowa), Moduł (bounded context) i Złożona domena (heksagonalna + DDD)" zoomable=true %}

## TL;DR

**CRUD.** Dla CRUD-a wybieram prostą architekturę warstwową albo Vertical Slice (sposób organizacji kodu według funkcji, czyli przypadków użycia, a nie według warstw). Logiki biznesowej jest mało,
więc korzystam z możliwości frameworka i ORM-a. Heksagonalna dałaby tu tylko dodatkowy kod
bez realnej korzyści. Jeśli reguł zacznie przybywać, refaktoryzuję ten obszar w stronę bogatszego modelu.

**Moduł modularnego monolitu.** Moduł traktuję jak bounded context: ma własne dane, publiczne API i ukryte wnętrze.
Moduły komunikują się przez kontrakty albo zdarzenia, nigdy przez cudze tabele.
Architekturę wewnętrzną dobieram dla każdego modułu osobno: prosty moduł robię CRUD-owo,
złożony heksagonalnie z DDD. Granic pilnuję testami architektury, dzięki czemu
w razie potrzeby mogę wydzielić moduł jako mikroserwis.

**Złożona domena biznesowa.** Przy złożonej domenie wybieram architekturę heksagonalną lub Clean z taktycznym DDD.
Domena jest w centrum i nie zależy od frameworka ani bazy. Reguły trzymam w agregatach
i value objectach, a nie w serwisach, więc łatwo je testować i zmieniać. Z infrastrukturą
łączę się przez porty i adaptery. Gdy model odczytu mocno różni się od zapisu, dokładam CQRS,
a gdy potrzebny jest pełny audyt, rozważam Event Sourcing. Stosuję to tylko tam,
gdzie złożoność domeny to uzasadnia.

W dalszej części posta rozwijam te punkty. Po kolei:

- krótko przedstawiam architektury, które warto znać,
- omawiam trzy przypadki: CRUD, moduł modularnego monolitu i złożoną domenę,
- pokazuję przykłady w PHP.

Kod z tego posta rozwinąłem w siedem przykładowych projektów w PHP i Laravelu, po jednym na każdy omawiany koncept:
architektura warstwowa, Vertical Slice, modularny monolit, architektura heksagonalna z DDD, CQRS, Event Sourcing i saga.
Znajdziesz je w repozytorium [Ziumper/software-architectures](https://github.com/Ziumper/software-architectures). Każdy projekt ma README z opisem konceptu.

## Jakie architektury warto znać

- **Warstwowa (Layered, N-tier):** prezentacja → logika biznesowa → dostęp do danych.
  Najprostsza i najbardziej znana.
- **Vertical Slice:** kod podzielony według funkcji (`CreateOrder`, `ListOrders`), a nie według warstw.
  Każdy „plaster” zawiera wszystko, czego potrzebuje dana operacja.
- **Heksagonalna (Ports & Adapters), Onion, Clean Architecture:** różnią się szczegółami, ale idea jest
  wspólna. Domena jest w środku, infrastruktura na zewnątrz, a zależności wskazują do środka.
- **CQRS (Command Query Responsibility Segregation):** osobny model do zapisu i osobny do odczytu.
- **Event-Driven i Event Sourcing:** komunikacja przez zdarzenia albo zapisywanie stanu jako
  sekwencji zdarzeń.
- **Na poziomie całego systemu:** monolit, **modularny monolit**, mikroserwisy.

Warto też zaznaczyć, że **DDD (Domain-Driven Design) nie jest architekturą**. To podejście do modelowania
domeny (bounded contexts, agregaty, value objects), które często łączy się z architekturą heksagonalną.
Warto o tym pamiętać, bo te pojęcia często się myli.

Myśl przewodnia całego posta: **architekturę dobieram do złożoności i tempa zmian w danym obszarze**,
a nie stosuję jednej wszędzie.

## Przypadek 1: CRUD

### Kiedy to CRUD

Proste zarządzanie danymi: słowniki, panel administracyjny, katalog produktów, ustawienia użytkownika.
Reguł biznesowych jest mało, zwykle kończą się na walidacji. Aplikacja głównie zapisuje i odczytuje dane.

### Jaka architektura

Wystarczy **architektura warstwowa** albo **Vertical Slice**:

```
Controller  →  Service  →  Repository (ORM)  →  baza danych
```

Encje ORM mogą być jednocześnie modelem. Nie potrzeba osobnego modelu domenowego ani mapowania
między warstwami. Większość pracy wykonuje framework: routing, walidacja, serializacja, ORM.

```php
final class CategoryController
{
    public function __construct(
        private CategoryRepository $categories,
        private ValidatorInterface $validator,
    ) {}

    public function create(Request $request): JsonResponse
    {
        $category = new Category(
            name: $request->get('name'),
            slug: $request->get('slug'),
        );

        $errors = $this->validator->validate($category);
        if (count($errors) > 0) {
            return new JsonResponse(['errors' => (string) $errors], 422);
        }

        $this->categories->save($category);

        return new JsonResponse(['id' => $category->getId()], 201);
    }
}
```

W takim kodzie nie ma nic do „chronienia”. Jest walidacja i zapis.

{% include figure.liquid path="assets/img/posts/software-architecture/crud-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks w dwóch kadrach: przy przeroście formy programista patrzy na wieżę z klocków Command, UseCase, Facade, Mapper, DTO, Adapter, Port i Entity i pyta, czy to wszystko, żeby zapisać nazwę; w wersji w sam raz wystarczą Controller, Service, Repository i baza danych" zoomable=true %}

### Na co uważać

- **Architektura heksagonalna z portami, adapterami i DTO na każdej warstwie to tu przerost formy.**
  Więcej plików, więcej mapowania i brak realnej korzyści.
- Jeśli w CRUD-zie zaczyna przybywać reguł biznesowych (warunki, stany, wyjątki od reguł),
  to sygnał, żeby przenieść ten obszar do bogatszego modelu. Lepiej zrobić to świadomie,
  niż dopisywać kolejne `if`-y w serwisie.

## Przypadek 2: moduł w modularnym monolicie

### Czym jest modularny monolit

To jedna aplikacja, wdrażana jako całość, ale podzielona na **niezależne moduły według obszarów
biznesowych**, np. `Sales`, `Billing`, `Inventory`. Łączy prostotę wdrożenia monolitu z porządkiem,
który kojarzy się z mikroserwisami.

### Zasady dobrego modułu

- **Moduł to bounded context.** Ma własny model i własne dane: osobny schemat lub tabele.
  Inne moduły nie robią joinów do jego tabel.
- **Moduł ma publiczne API:** fasadę albo kontrakty (interfejsy, DTO, zdarzenia).
  Cała reszta jest wewnętrzna.
- **Moduły komunikują się na dwa sposoby:**
  - synchronicznie, przez publiczny interfejs innego modułu,
  - asynchronicznie, przez **zdarzenia integracyjne** (na początku in-process event bus,
    później, jeśli trzeba, broker wiadomości).
- **Każdy moduł może mieć inną architekturę wewnętrzną.** Moduł słowników może być prostym CRUD-em,
  a moduł rozliczeń może mieć architekturę heksagonalną z DDD. To chyba najważniejsza myśl w tym punkcie.

Przykładowa struktura:

```
src/
  Sales/
    Api/             ← publiczne kontrakty: fasada, DTO, zdarzenia
    Application/
    Domain/
    Infrastructure/
  Billing/
    Api/
    Application/
    Domain/
    Infrastructure/
  Dictionaries/      ← prosty moduł CRUD, bez podziału na warstwy domenowe
```

Publiczne API modułu `Billing`, z którego korzystają inne moduły:

```php
namespace App\Billing\Api;

interface BillingFacade
{
    public function issueInvoice(IssueInvoiceRequest $request): InvoiceId;

    public function isInvoicePaid(InvoiceId $id): bool;
}
```

Zdarzenie integracyjne publikowane przez moduł `Sales`:

```php
namespace App\Sales\Api\Event;

final readonly class OrderPlaced
{
    public function __construct(
        public string $orderId,
        public string $customerId,
        public int $totalAmountInCents,
        public string $currency,
    ) {}
}
```

Moduł `Billing` reaguje na to zdarzenie i wystawia fakturę. `Sales` nie wie nic o fakturach,
a `Billing` nie zagląda do tabel `Sales`. Zdarzenie zawiera proste typy, a nie obiekty domenowe,
bo jest kontraktem między modułami, a nie częścią modelu.

### Jak pilnować granic

Same konwencje nie wystarczą, bo pod presją czasu ktoś w końcu zaimportuje klasę z cudzego modułu.
Granice warto sprawdzać automatycznie w CI. W PHP służy do tego [Deptrac](https://github.com/deptrac/deptrac),
w Javie ArchUnit, w .NET NetArchTest.

Uproszczony przykład konfiguracji Deptrac, w którym moduły mogą korzystać tylko z publicznego API
innych modułów:

```yaml
deptrac:
  paths:
    - ./src
  layers:
    - name: Sales
      collectors:
        - type: classLike
          value: ^App\\Sales\\(?!Api\\).*
    - name: SalesApi
      collectors:
        - type: classLike
          value: ^App\\Sales\\Api\\.*
    - name: Billing
      collectors:
        - type: classLike
          value: ^App\\Billing\\(?!Api\\).*
    - name: BillingApi
      collectors:
        - type: classLike
          value: ^App\\Billing\\Api\\.*
  ruleset:
    Sales: [SalesApi, BillingApi]
    Billing: [BillingApi, SalesApi]
```

{% include figure.liquid path="assets/img/posts/software-architecture/modular-monolith-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks: budynek modularnego monolitu z pokojami Sales, Billing i Inventory, każdy z drzwiami API; robot w module Sales próbuje przewiercić ścianę do tabel Billing, żeby zrobić szybki JOIN, ale Deptrac krzyczy STOP, a programista przypomina: tylko przez API" zoomable=true %}

### Korzyści i ryzyka

Korzyści:

- jedno wdrożenie, brak opóźnień sieciowych i transakcji rozproszonych,
- wyraźne granice i mniejsze ryzyko, że zmiana w jednym obszarze zepsuje inny,
- dobrze odseparowany moduł można później **wydzielić jako mikroserwis**.

Ryzyka:

- bez pilnowania granic modularny monolit szybko zamienia się w „big ball of mud”,
- wspólna baza danych kusi, żeby „na szybko” zrobić join między modułami. Trzeba tego zakazać.

## Przypadek 3: złożona domena biznesowa

### Po czym ją poznać

- Dużo powiązanych reguł, np. „rabat przysługuje, jeśli klient ma status X,
  zamówienie przekracza kwotę Y i od ostatniego zakupu nie minęło Z dni”.
- Obiekty mają **stany i przejścia**: zamówienie jest nowe, opłacone, wysłane, zwrócone.
- Wymagania często się zmieniają.
- Biznes używa własnego języka: polisa, szkoda, rezerwacja, rozliczenie.

Typowe przykłady to ubezpieczenia, finanse, logistyka, systemy rezerwacyjne
i e-commerce z rozbudowanymi promocjami.

### Jaka architektura

**Architektura heksagonalna (albo Clean lub Onion) połączona z taktycznym DDD.**

```
Adaptery wejściowe      REST, CLI, konsument kolejki
        ↓
Warstwa aplikacji       przypadki użycia (use cases), transakcje, orkiestracja
        ↓
Domena                  agregaty, value objects, zdarzenia domenowe, reguły
        ↑
Porty                   interfejsy, np. OrderRepository, PaymentGateway
        ↑
Adaptery wyjściowe      Doctrine, klient HTTP, broker wiadomości
```

Najważniejsza zasada: **domena nie zależy od niczego zewnętrznego**. Nie wie, czy dane trafiają
do MySQL-a, czy do pliku, i nie wie, czy wywołanie przyszło z kontrolera HTTP, czy z kolejki.

### Elementy DDD, które warto znać

- **Ubiquitous Language:** kod używa tych samych pojęć co biznes. Jeśli ekspert mówi „anulować polisę”,
  w kodzie jest `Policy::cancel()`, a nie `setStatus(3)`.
- **Bounded Context:** to samo pojęcie może mieć różne znaczenie w różnych częściach systemu.
  „Klient” w sprzedaży i „klient” w windykacji to dwa różne modele.
- **Agregat:** grupa obiektów zmienianych razem, z jednym korzeniem. Jest granicą spójności
  i transakcji, a jego zadaniem jest pilnowanie niezmienników (invariants).
- **Value Object:** niemutowalny obiekt porównywany po wartości, który sam się waliduje,
  np. `Money`, `Email`, `DateRange`.
- **Zdarzenie domenowe:** informacja, że w domenie stało się coś ważnego, np. `OrderPaid`.
- **Repozytorium:** interfejs (port) w domenie, implementacja (adapter) w infrastrukturze.

### Bogaty model zamiast anemicznego

{% include figure.liquid path="assets/img/posts/software-architecture/rich-model-pl.svg" class="img-fluid rounded z-depth-1" alt="Komiks w dwóch kadrach: w modelu anemicznym trzy serwisy wołają setStatus(PAID) na zamówieniu i pojawia się podwójna płatność; w bogatym modelu zamówienie samo odmawia drugiego pay() i rzuca OrderCannotBePaidException" zoomable=true %}

W **modelu anemicznym** encja ma tylko gettery i settery, a reguły są rozsiane po serwisach:

```php
// Każdy serwis może ustawić dowolny status. Reguła "tylko nowe zamówienie można opłacić"
// istnieje tylko wtedy, gdy ktoś o niej pamięta.
$order->setStatus(OrderStatus::Paid);
$entityManager->flush();
```

W **bogatym modelu** reguły są w agregacie, a niepoprawnego stanu nie da się osiągnąć:

```php
namespace App\Sales\Domain;

final class Order
{
    private OrderStatus $status = OrderStatus::New;

    /** @var list<object> */
    private array $events = [];

    /** @param list<OrderLine> $lines */
    public function __construct(
        private readonly OrderId $id,
        private array $lines,
    ) {
        if ($lines === []) {
            throw new EmptyOrderException();
        }
    }

    public function pay(Money $amount): void
    {
        if ($this->status !== OrderStatus::New) {
            throw new OrderCannotBePaidException($this->id, $this->status);
        }

        if (!$amount->equals($this->total())) {
            throw new InvalidPaymentAmountException($amount, $this->total());
        }

        $this->status = OrderStatus::Paid;
        $this->events[] = new OrderPaid($this->id, $amount);
    }

    public function total(): Money
    {
        return array_reduce(
            $this->lines,
            fn (Money $sum, OrderLine $line) => $sum->add($line->subtotal()),
            Money::zero($this->lines[0]->currency()),
        );
    }

    /** @return list<object> */
    public function releaseEvents(): array
    {
        $events = $this->events;
        $this->events = [];

        return $events;
    }
}
```

Value object `Money`:

```php
namespace App\Sales\Domain;

final readonly class Money
{
    public function __construct(
        public int $amountInCents,
        public Currency $currency,
    ) {
        if ($amountInCents < 0) {
            throw new \InvalidArgumentException('Amount cannot be negative.');
        }
    }

    public static function zero(Currency $currency): self
    {
        return new self(0, $currency);
    }

    public function add(self $other): self
    {
        if ($other->currency !== $this->currency) {
            throw new CurrencyMismatchException($this->currency, $other->currency);
        }

        return new self($this->amountInCents + $other->amountInCents, $this->currency);
    }

    public function equals(self $other): bool
    {
        return $this->amountInCents === $other->amountInCents
            && $this->currency === $other->currency;
    }
}
```

Kwoty trzymam w groszach jako `int`, bo liczby zmiennoprzecinkowe nie nadają się do pieniędzy
(pisałem o tym w poście o [floatach i tajemnicy zera](/blog/2025/Floats-and-mystery-of-zero/)).

### Port i adapter

Port to interfejs w domenie:

```php
namespace App\Sales\Domain;

interface OrderRepository
{
    public function get(OrderId $id): Order;

    public function save(Order $order): void;
}
```

Adapter w infrastrukturze, np. oparty na Doctrine:

```php
namespace App\Sales\Infrastructure\Persistence;

final class DoctrineOrderRepository implements OrderRepository
{
    public function __construct(private EntityManagerInterface $em) {}

    public function get(OrderId $id): Order
    {
        return $this->em->find(Order::class, $id->value)
            ?? throw new OrderNotFoundException($id);
    }

    public function save(Order $order): void
    {
        $this->em->persist($order);
        $this->em->flush();
    }
}
```

I przypadek użycia w warstwie aplikacji, który tylko orkiestruje:

```php
namespace App\Sales\Application;

final class PayForOrderHandler
{
    public function __construct(
        private OrderRepository $orders,
        private EventDispatcher $events,
    ) {}

    public function __invoke(PayForOrder $command): void
    {
        $order = $this->orders->get(new OrderId($command->orderId));

        $order->pay(new Money($command->amountInCents, Currency::from($command->currency)));

        $this->orders->save($order);

        foreach ($order->releaseEvents() as $event) {
            $this->events->dispatch($event);
        }
    }
}
```

Handler nie zawiera żadnej reguły biznesowej. Pobiera agregat, wywołuje na nim metodę, zapisuje
i publikuje zdarzenia. Reguły są w `Order`, więc testuję je zwykłym testem jednostkowym,
bez bazy i bez frameworka:

```php
public function test_paid_order_cannot_be_paid_again(): void
{
    $order = OrderMother::withTotal(10_000, Currency::PLN);
    $order->pay(new Money(10_000, Currency::PLN));

    $this->expectException(OrderCannotBePaidException::class);

    $order->pay(new Money(10_000, Currency::PLN));
}
```

### Kiedy dołożyć więcej

- **CQRS**, gdy odczyty bardzo różnią się od zapisów. Zapis idzie przez agregaty, a odczyt
  (listy, raporty, wyszukiwanie) przez proste zapytania SQL albo osobne widoki.
- **Event Sourcing**, gdy potrzebujesz pełnej historii zmian: audytu, odtwarzania stanu z przeszłości,
  analizy, jak doszło do danego wyniku. To duży koszt złożoności, więc nie stosuję go domyślnie.
- **Saga albo Process Manager** dla procesów rozciągniętych w czasie lub obejmujących
  kilka agregatów albo modułów, np. zamówienie, płatność, rezerwacja towaru i wysyłka.

### Korzyści i koszty

Korzyści:

- reguły biznesowe łatwo testować jednostkowo,
- zmiana infrastruktury (baza, broker, zewnętrzne API) nie rusza domeny,
- kod odzwierciedla biznes, więc łatwiej rozmawiać z ekspertami domenowymi.

Koszty:

- więcej kodu: interfejsy, mapowania, DTO, osobne klasy dla komend i handlerów,
- wyższy próg wejścia dla zespołu,
- przy prostych przypadkach to przerost formy.

Warto znać te koszty, bo dobra decyzja architektoniczna to zawsze kompromis, a nie wybór modnej nazwy.

## Porównanie

|                       | CRUD                              | Moduł modularnego monolitu                        | Złożona domena                       |
| --------------------- | --------------------------------- | ------------------------------------------------- | ------------------------------------ |
| **Architektura**      | Warstwowa lub Vertical Slice      | Bounded context z publicznym API, wnętrze dowolne | Heksagonalna lub Clean + DDD         |
| **Model**             | Encje ORM                         | Własny model i własne dane                        | Bogaty model domenowy                |
| **Gdzie jest logika** | W serwisach, prosta               | Zależy od modułu                                  | W agregatach i value objectach       |
| **Komunikacja**       | Bezpośrednio z bazą przez ORM     | Kontrakty i zdarzenia między modułami             | Porty i adaptery, zdarzenia domenowe |
| **Główne ryzyko**     | Rozrost reguł bez refaktoryzacji  | Łamanie granic modułów                            | Przerost formy                       |

## Podsumowanie

1. **Nie ma jednej najlepszej architektury.** Dobieraj ją do złożoności i tempa zmian w danym obszarze.
2. **CRUD rób prosto:** architektura warstwowa lub Vertical Slice i możliwości frameworka.
3. **Moduł modularnego monolitu to bounded context** z własnymi danymi i publicznym API.
   Granic pilnuj automatycznie, np. Deptrakiem.
4. **W modularnym monolicie każdy moduł może mieć inną architekturę.** Prosto tam, gdzie wystarczy,
   staranniej tam, gdzie domena tego wymaga.
5. **Złożoną domenę izoluj od infrastruktury:** architektura heksagonalna, bogaty model,
   agregaty i value objects.
6. **CQRS i Event Sourcing to dodatki**, a nie punkt wyjścia. Stosuj je, gdy masz konkretny powód.
7. **Pamiętaj o kosztach**, nie tylko o zaletach.

Całość w jednym zdaniu:

> Architekturę dobieram do problemu. Modularny monolit pozwala łączyć różne podejścia w jednym systemie:
> prosto tam, gdzie wystarczy, i staranniej tam, gdzie domena tego wymaga.

## Od czego zacząć czytanie

- [Ziumper/software-architectures](https://github.com/Ziumper/software-architectures): moje przykładowe projekty w PHP i Laravelu do tego posta,
  po jednym na każdy koncept.
- Eric Evans, _Domain-Driven Design: Tackling Complexity in the Heart of Software_: książka,
  od której zaczęło się DDD.
- Vaughn Vernon, _Implementing Domain-Driven Design_: bardziej praktyczne podejście do tych samych tematów.
- Alistair Cockburn, [_Hexagonal Architecture_](https://alistair.cockburn.us/hexagonal-architecture/):
  oryginalny opis architektury portów i adapterów.
- Robert C. Martin, [_The Clean Architecture_](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).
- Martin Fowler, [_CQRS_](https://martinfowler.com/bliki/CQRS.html) i
  [_Anemic Domain Model_](https://martinfowler.com/bliki/AnemicDomainModel.html).
- Jimmy Bogard, [_Vertical Slice Architecture_](https://www.jimmybogard.com/vertical-slice-architecture/).
- Kamil Grzybek, [_Modular Monolith with DDD_](https://github.com/kgrzybek/modular-monolith-with-ddd):
  bardzo rozbudowany przykładowy projekt w .NET, przydatny niezależnie od języka.
- [Deptrac](https://github.com/deptrac/deptrac): statyczna analiza zależności między warstwami i modułami w PHP.
