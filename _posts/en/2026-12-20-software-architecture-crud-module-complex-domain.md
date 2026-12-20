---
layout: post
title: "Which architecture to choose? CRUD, a modular monolith module and a complex domain"
date: 2026-12-20
tags: architecture ddd php software-engineering
description: "An overview of software architectures (layered, Vertical Slice, hexagonal, Clean, CQRS, Event Sourcing) and how to use them in three typical cases: a simple CRUD, a module of a modular monolith and a complex business domain. With PHP examples."
thumbnail: assets/img/posts/software-architecture/thumbnail.svg
giscus_comments: true
toc:
  sidebar: left
---

Which architecture should you choose for a new part of a system? "It depends" is true,
but not very helpful. In this post I show what it depends on, using three typical cases:
a simple CRUD, a module of a modular monolith and a complex business domain.

Knowing pattern names is only the beginning. What matters most is **matching the architecture to the problem**,
because not every part of a system needs the same approach.

{% include figure.liquid path="assets/img/posts/software-architecture/hero-en.svg" class="img-fluid rounded z-depth-1" alt="Comic: a developer says “It depends!”, a robot asks “On what?!”, and next to them stand three doors: CRUD (layered), Module (bounded context) and Complex domain (hexagonal + DDD)" zoomable=true %}

## TL;DR

**CRUD.** For a CRUD I choose a simple layered architecture or Vertical Slice (a way of organizing code by feature, that is by use case, instead of by layer). There is little business logic,
so I rely on what the framework and the ORM provide. Hexagonal architecture would only add code
without any real benefit. If the rules start to grow, I refactor that area towards a richer model.

**Modular monolith module.** I treat a module as a bounded context: it has its own data, a public API and hidden internals.
Modules communicate through contracts or events, never through each other's tables.
I choose the internal architecture per module: a simple module is a CRUD, a complex one is hexagonal
with DDD. I enforce the boundaries with architecture tests, so if needed I can extract a module
into a microservice.

**Complex business domain.** For a complex domain I choose hexagonal or Clean architecture with tactical DDD.
The domain is at the centre and does not depend on the framework or the database. I keep the rules
in aggregates and value objects rather than in services, so they are easy to test and change.
I connect to the infrastructure through ports and adapters. When the read model is very different
from the write model, I add CQRS, and when a full audit trail is needed, I consider Event Sourcing.
I only use this where the complexity of the domain justifies it.

In the rest of the post I expand on these points. In order:

- a short overview of the architectures worth knowing,
- the three cases: a CRUD, a modular monolith module and a complex domain,
- examples in PHP.

I expanded the code from this post into seven example projects in PHP and Laravel, one for each concept discussed:
layered architecture, Vertical Slice, modular monolith, hexagonal architecture with DDD, CQRS, Event Sourcing and a saga.
You can find them in the [Ziumper/software-architectures](https://github.com/Ziumper/software-architectures) repository. Each project has a README that explains the concept.

## Architectures worth knowing

- **Layered (N-tier):** presentation → business logic → data access.
  The simplest and best known one.
- **Vertical Slice:** code split by feature (`CreateOrder`, `ListOrders`) instead of by layer.
  Each "slice" contains everything a given operation needs.
- **Hexagonal (Ports & Adapters), Onion, Clean Architecture:** they differ in details, but share
  one idea. The domain is in the middle, infrastructure is on the outside, and dependencies point inwards.
- **CQRS (Command Query Responsibility Segregation):** a separate model for writes and for reads.
- **Event-Driven and Event Sourcing:** communication through events, or storing state as a sequence
  of events.
- **At the level of the whole system:** monolith, **modular monolith**, microservices.

It is also worth pointing out that **DDD (Domain-Driven Design) is not an architecture**. It is an approach
to modelling the domain (bounded contexts, aggregates, value objects) that is often combined with
hexagonal architecture. It is worth keeping in mind, because the two are often confused.

The main idea of this post: **I choose the architecture based on how complex an area is and how often
it changes**, instead of using one approach everywhere.

## Case 1: CRUD

### When it is a CRUD

Simple data management: dictionaries, an admin panel, a product catalogue, user settings.
There are few business rules, usually nothing beyond validation. The application mostly writes and reads data.

### Which architecture

A **layered architecture** or **Vertical Slice** is enough:

```
Controller  →  Service  →  Repository (ORM)  →  database
```

ORM entities can be the model at the same time. There is no need for a separate domain model or mapping
between layers. The framework does most of the work: routing, validation, serialization, ORM.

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

There is nothing to "protect" in this code. It validates and saves.

{% include figure.liquid path="assets/img/posts/software-architecture/crud-en.svg" class="img-fluid rounded z-depth-1" alt="Two-panel comic: in the overkill panel a developer looks at a tower of Command, UseCase, Facade, Mapper, DTO, Adapter, Port and Entity blocks and asks whether all this is needed to save a name; in the just right panel a Controller, Service, Repository and a database are enough" zoomable=true %}

### What to watch out for

- **Hexagonal architecture with ports, adapters and DTOs on every layer is overkill here.**
  More files, more mapping and no real benefit.
- If business rules start to pile up in a CRUD (conditions, states, exceptions to the rules),
  that is a signal to move this area to a richer model. It is better to do that deliberately
  than to keep adding `if` statements to a service.

## Case 2: a module in a modular monolith

### What a modular monolith is

It is a single application, deployed as a whole, but split into **independent modules by business area**,
for example `Sales`, `Billing`, `Inventory`. It combines the simple deployment of a monolith with the
kind of order people associate with microservices.

### Rules of a good module

- **A module is a bounded context.** It has its own model and its own data: a separate schema or tables.
  Other modules do not join its tables.
- **A module has a public API:** a facade or contracts (interfaces, DTOs, events).
  Everything else is internal.
- **Modules communicate in two ways:**
  - synchronously, through another module's public interface,
  - asynchronously, through **integration events** (an in-process event bus at first,
    a message broker later if needed).
- **Each module can have a different internal architecture.** A dictionaries module can be a simple CRUD,
  while a billing module can use hexagonal architecture with DDD. This is probably the most important
  point in this section.

An example structure:

```
src/
  Sales/
    Api/             ← public contracts: facade, DTOs, events
    Application/
    Domain/
    Infrastructure/
  Billing/
    Api/
    Application/
    Domain/
    Infrastructure/
  Dictionaries/      ← a simple CRUD module, no domain layers
```

The public API of the `Billing` module, used by other modules:

```php
namespace App\Billing\Api;

interface BillingFacade
{
    public function issueInvoice(IssueInvoiceRequest $request): InvoiceId;

    public function isInvoicePaid(InvoiceId $id): bool;
}
```

An integration event published by the `Sales` module:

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

The `Billing` module reacts to this event and issues an invoice. `Sales` knows nothing about invoices,
and `Billing` does not look into the `Sales` tables. The event contains plain types, not domain objects,
because it is a contract between modules, not part of the model.

### How to enforce the boundaries

Conventions alone are not enough: under time pressure someone will eventually import a class from another
module. Boundaries are worth checking automatically in CI. In PHP you can use
[Deptrac](https://github.com/deptrac/deptrac), in Java ArchUnit, in .NET NetArchTest.

A simplified Deptrac configuration where modules may only use the public API of other modules:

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

{% include figure.liquid path="assets/img/posts/software-architecture/modular-monolith-en.svg" class="img-fluid rounded z-depth-1" alt="Comic: a modular monolith building with Sales, Billing and Inventory rooms, each with an API door; a robot in the Sales module tries to drill through the wall into the Billing tables for a quick JOIN, but Deptrac shouts STOP and a developer reminds it: only through the API" zoomable=true %}

### Benefits and risks

Benefits:

- one deployment, no network latency and no distributed transactions,
- clear boundaries and a lower risk that a change in one area breaks another,
- a well separated module can later be **extracted into a microservice**.

Risks:

- without enforced boundaries a modular monolith quickly turns into a "big ball of mud",
- a shared database tempts people to "quickly" join tables across modules. That has to be forbidden.

## Case 3: a complex business domain

### How to recognize it

- Many related rules, for example "a discount applies if the customer has status X,
  the order exceeds amount Y and fewer than Z days have passed since the last purchase".
- Objects have **states and transitions**: an order is new, paid, shipped, returned.
- Requirements change often.
- The business uses its own language: policy, claim, reservation, settlement.

Typical examples are insurance, finance, logistics, booking systems
and e-commerce with complex promotions.

### Which architecture

**Hexagonal architecture (or Clean, or Onion) combined with tactical DDD.**

```
Input adapters          REST, CLI, queue consumer
        ↓
Application layer       use cases, transactions, orchestration
        ↓
Domain                  aggregates, value objects, domain events, rules
        ↑
Ports                   interfaces, e.g. OrderRepository, PaymentGateway
        ↑
Output adapters         Doctrine, HTTP client, message broker
```

The key rule: **the domain does not depend on anything external**. It does not know whether data goes
to MySQL or to a file, and it does not know whether a call came from an HTTP controller or from a queue.

### DDD building blocks worth knowing

- **Ubiquitous Language:** the code uses the same terms as the business. If an expert says "cancel a policy",
  the code has `Policy::cancel()`, not `setStatus(3)`.
- **Bounded Context:** the same term can mean different things in different parts of the system.
  A "customer" in sales and a "customer" in debt collection are two different models.
- **Aggregate:** a group of objects changed together, with a single root. It is the consistency
  and transaction boundary, and its job is to protect invariants.
- **Value Object:** an immutable object compared by value that validates itself,
  for example `Money`, `Email`, `DateRange`.
- **Domain event:** information that something important happened in the domain, for example `OrderPaid`.
- **Repository:** an interface (port) in the domain, an implementation (adapter) in the infrastructure.

### A rich model instead of an anemic one

{% include figure.liquid path="assets/img/posts/software-architecture/rich-model-en.svg" class="img-fluid rounded z-depth-1" alt="Two-panel comic: in the anemic model three services call setStatus(PAID) on an order and it gets paid twice; in the rich model the order itself refuses a second pay() and throws OrderCannotBePaidException" zoomable=true %}

In an **anemic model** the entity has only getters and setters, and the rules are scattered across services:

```php
// Any service can set any status. The rule "only a new order can be paid"
// exists only as long as someone remembers it.
$order->setStatus(OrderStatus::Paid);
$entityManager->flush();
```

In a **rich model** the rules live in the aggregate, and an invalid state cannot be reached:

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

The `Money` value object:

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

I keep amounts in cents as an `int`, because floating point numbers are not suitable for money
(I wrote about it in the post about [floats and the mystery of zero](/blog/2025/Floats-and-mystery-of-zero/)).

### Port and adapter

The port is an interface in the domain:

```php
namespace App\Sales\Domain;

interface OrderRepository
{
    public function get(OrderId $id): Order;

    public function save(Order $order): void;
}
```

The adapter lives in the infrastructure, for example based on Doctrine:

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

And a use case in the application layer, which only orchestrates:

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

The handler contains no business rules. It loads the aggregate, calls a method on it, saves it
and publishes the events. The rules are in `Order`, so I test them with a plain unit test,
without a database and without a framework:

```php
public function test_paid_order_cannot_be_paid_again(): void
{
    $order = OrderMother::withTotal(10_000, Currency::PLN);
    $order->pay(new Money(10_000, Currency::PLN));

    $this->expectException(OrderCannotBePaidException::class);

    $order->pay(new Money(10_000, Currency::PLN));
}
```

### When to add more

- **CQRS**, when reads are very different from writes. Writes go through aggregates, while reads
  (lists, reports, search) use plain SQL queries or separate views.
- **Event Sourcing**, when you need the full history of changes: auditing, rebuilding past state,
  analysing how a given result came about. It adds a lot of complexity, so I do not use it by default.
- **Saga or Process Manager** for processes that span time or several aggregates or modules,
  for example order, payment, stock reservation and shipping.

### Benefits and costs

Benefits:

- business rules are easy to unit test,
- changing the infrastructure (database, broker, external API) does not touch the domain,
- the code reflects the business, so it is easier to talk to domain experts.

Costs:

- more code: interfaces, mappings, DTOs, separate classes for commands and handlers,
- a steeper learning curve for the team,
- overkill for simple cases.

These costs are worth knowing, because a good architecture decision is always a trade-off, not a choice of a trendy name.

## Comparison

|                    | CRUD                                  | Modular monolith module                           | Complex domain                       |
| ------------------ | ------------------------------------- | ------------------------------------------------- | ------------------------------------ |
| **Architecture**   | Layered or Vertical Slice             | Bounded context with a public API, any internals  | Hexagonal or Clean + DDD             |
| **Model**          | ORM entities                          | Own model and own data                            | Rich domain model                    |
| **Where logic is** | In services, simple                   | Depends on the module                             | In aggregates and value objects      |
| **Communication**  | Directly with the database via ORM    | Contracts and events between modules              | Ports and adapters, domain events    |
| **Main risk**      | Growing rules without refactoring     | Broken module boundaries                          | Overengineering                      |

## Summary

1. **There is no single best architecture.** Choose it based on how complex an area is and how often it changes.
2. **Keep a CRUD simple:** a layered architecture or Vertical Slice and the framework's features.
3. **A modular monolith module is a bounded context** with its own data and a public API.
   Enforce the boundaries automatically, for example with Deptrac.
4. **In a modular monolith each module can have a different architecture.** Simple where that is enough,
   more careful where the domain needs it.
5. **Isolate a complex domain from the infrastructure:** hexagonal architecture, a rich model,
   aggregates and value objects.
6. **CQRS and Event Sourcing are add-ons**, not the starting point. Use them when you have a specific reason.
7. **Remember the costs**, not only the benefits.

The whole thing in one sentence:

> I choose the architecture to fit the problem. A modular monolith lets me combine different approaches
> in one system: simple where that is enough, and more careful where the domain needs it.

## Further reading

- [Ziumper/software-architectures](https://github.com/Ziumper/software-architectures): my example PHP and Laravel projects for this post,
  one for each concept.
- Eric Evans, _Domain-Driven Design: Tackling Complexity in the Heart of Software_: the book
  that started DDD.
- Vaughn Vernon, _Implementing Domain-Driven Design_: a more practical take on the same topics.
- Alistair Cockburn, [_Hexagonal Architecture_](https://alistair.cockburn.us/hexagonal-architecture/):
  the original description of ports and adapters.
- Robert C. Martin, [_The Clean Architecture_](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).
- Martin Fowler, [_CQRS_](https://martinfowler.com/bliki/CQRS.html) and
  [_Anemic Domain Model_](https://martinfowler.com/bliki/AnemicDomainModel.html).
- Jimmy Bogard, [_Vertical Slice Architecture_](https://www.jimmybogard.com/vertical-slice-architecture/).
- Kamil Grzybek, [_Modular Monolith with DDD_](https://github.com/kgrzybek/modular-monolith-with-ddd):
  a very extensive sample project in .NET, useful whatever language you use.
- [Deptrac](https://github.com/deptrac/deptrac): static analysis of dependencies between layers and modules in PHP.
