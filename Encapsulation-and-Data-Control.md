# Encapsulation and Data Control

---

## Encapsulation

Hiding internal state and forcing changes to go through methods so business rules are always enforced. Outside code can read but cannot write directly.

```csharp
// BAD - anyone can set anything
public int Qty { get; set; }

// GOOD - read freely, change only through method
public int Qty { get; private set; }

public void SetQty(int newQty)
{
    if (newQty < 0)
        throw new DomainException("Quantity cannot be negative.");
    Qty += newQty;
}
```

In my project every entity uses private setters. The `_orderItems` list is private and exposed only as `IReadOnlyCollection<OrderItem>` so nothing outside the `Order` class can add or remove items directly.

---

## IReadOnlyCollection vs List

Exposing a `List` lets outside code call `.Add()` and bypass my business rules. Exposing `IReadOnlyCollection` prevents that while still allowing iteration.

```csharp
private List<OrderItem> _items = [];                         // real storage

public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();
// outside code can foreach over Items
// outside code CANNOT call Items.Add() - no such method on IReadOnlyCollection
```

I use this pattern in `Order.cs`. The only way to add an item is through `order.AddItem()` which enforces all the rules.

---

## Readonly

Set once in the constructor, never reassigned after that. Perfect for injected dependencies.

```csharp
public class OrderService
{
    private readonly IOrderRepository _repo;    // set once in constructor

    public OrderService(IOrderRepository repo)
    {
        _repo = repo;    // assigned here, cannot be changed again
    }
}
```

Every injected service in my project uses `readonly`. This makes it clear that the dependency is fixed for the lifetime of the object.

### readonly vs const

```csharp
public const decimal TaxRate = 0.08m;        // compile-time, must be a literal, never changes
public readonly decimal TaxRate;             // runtime, set in constructor, cannot change after
```

Use `const` for true constants like tax rates or fixed strings.
Use `readonly` for values that are set at runtime but should not change after construction.

---

## Null Handling

### Nullable types

A value type that can also hold null.

```csharp
int  count = null;    // ERROR - int cannot be null
int? count = null;    // OK - nullable int
```

### Null coalescing

Use a default if the value is null.

```csharp
string name = customer?.Name ?? "Guest";
//            ^ if customer is null, skip .Name
//                               ^ if result is null, use "Guest"
```

### Null conditional

Safely access a member of a potentially null object.

```csharp
order?.Cancel();    // only calls Cancel() if order is not null
```

### Null forgiving throw — pattern I use in my project

```csharp
Order order = await _repo.GetByIdAsync(id)
    ?? throw new DomainException("Order not found.");
// if GetByIdAsync returns null, throw immediately
// after this line, "order" is guaranteed non-null
```

I use this pattern in every service method that fetches an entity. It keeps the code clean — no separate null check needed.