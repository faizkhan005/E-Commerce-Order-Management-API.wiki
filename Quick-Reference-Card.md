# Quick Reference Card

One-line summary of every concept. Good for a quick scan before an interview.

---

## Core Concepts

| Concept | One line summary |
|---------|-----------------|
| Class | Blueprint for creating objects |
| Object | An instance of a class created with `new` |
| Constructor | Runs on `new`, used to enforce required fields |
| Encapsulation | Private state, controlled access via methods |
| Access modifiers | `public` anyone, `private` this class only, `protected` + children, `internal` this project |
| Property | Controlled access to a value, can have get/set logic |
| Field | Raw variable storage inside a class |
---

## Inheritance and Polymorphism

| Concept | One line summary |
|---------|-----------------|
| Inheritance | Child gets all parent members and can add its own |
| `this` | Refers to the current object |
| `base` | Refers to the parent class |
| Method overriding | Child replaces parent's `virtual` method using `override` |
| Method overloading | Same method name, different parameters, same class |
| `virtual` | Marks a method that child classes are allowed to override |
| `override` | Child's replacement for a parent's virtual method |

**Overriding vs Overloading in one line:**
Overriding = same parameters, different class. Overloading = different parameters, same class.

---

## Abstractions

| Concept | One line summary |
|---------|-----------------|
| Abstract class | Cannot instantiate directly, child must implement abstract methods |
| Interface | Contract only, no implementation, a class can implement many |
| Sealed class | Cannot be inherited further |
| Sealed method | Cannot be overridden further down the chain |

**Interface vs Abstract class in one line:**
Interface = what a class can do. Abstract class = what a class is.

---

## Data Control

| Concept | One line summary |
|---------|-----------------|
| `readonly` | Set once in constructor, never reassigned after |
| `const` | Compile-time constant, must be a literal value |
| `IReadOnlyCollection` | Expose a list for reading only, no Add/Remove |
| Null coalescing `??` | Use the right side if the left is null |
| Null conditional `?.` | Only access the member if the object is not null |

---

## Modern Patterns

| Concept | One line summary |
|---------|-----------------|
| Record | Immutable DTO with value equality built in |
| Generics `<T>` | Type placeholder decided at usage time |
| Static | Belongs to the class itself, not to any instance |
| Exception handling | `try` runs code, `catch` handles failure, `finally` always runs |
| Custom exception | Inherit from `Exception` to create named error types |
| Dependency injection | Dependencies passed in from outside, not created internally |
| Scoped lifetime | One instance per HTTP request |
| Singleton lifetime | One instance for the entire app lifetime |
| Transient lifetime | New instance every time it is requested |

---

## Things I built in my project that map to these concepts

| What I built | Concept it demonstrates |
|---|---|
| `private List<OrderItem> _orderItems` + `IReadOnlyCollection` | Encapsulation |
| `public Guid OrderID { get; private set; }` | Encapsulation, access modifiers |
| `Order(Guid customerId)` constructor with guard | Constructor, encapsulation |
| `DomainException : Exception` | Inheritance |
| `: base(message)` in DomainException | `base` keyword |
| Three DomainException constructors | Constructor overloading |
| `IPaymentGateway`, `IOrderRepository` etc | Interfaces |
| `FakePaymentGateway : IPaymentGateway` | Interface implementation |
| `public decimal LineTotal => Qty * ListPrice` | Computed property, no setter |
| `private readonly IOrderRepository _repo` | Readonly, dependency injection |
| `AddScoped<IOrderService, OrderService>()` | Dependency injection, scoped lifetime |
| `?? throw new DomainException(...)` | Null handling |
| `record CreateOrderRequest` | Records |
| `Task<Order?>`, `List<OrderItem>`, `DbSet<Order>` | Generics |