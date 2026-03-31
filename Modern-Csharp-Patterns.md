<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modern C# Patterns</h1>
<hr>
<h2>Records</h2>
<p>Immutable data containers with value equality built in. Perfect for DTOs — data that should not change after creation.</p>
<pre><code class="language-csharp">// class - reference equality (two objects with same data are NOT equal)
// record - value equality (two records with same data ARE equal)

public record CreateOrderRequest(Guid CustomerID, List&lt;AddOrderItemRequest&gt; Items);

// or with property syntax:
public record CreateOrderRequest
{
    public Guid CustomerID { get; init; }   // init = set once at creation, never again
    public List&lt;AddOrderItemRequest&gt; Items { get; init; } = [];
}
</code></pre>
<p>In my project all DTOs in the <code>Contracts/</code> folder are records. They carry data in and out of the API and are never modified after creation.</p>
<hr>
<h2>Generics</h2>
<p>Write code that works with any type. The type is decided at usage time, not when the class is written.</p>
<pre><code class="language-csharp">public class Repository&lt;T&gt;               // T = placeholder for a type
{
    private List&lt;T&gt; _items = new();

    public void Add(T item) =&gt; _items.Add(item);
    public T? GetById(int id) =&gt; _items.ElementAtOrDefault(id);
}

var orderRepo = new Repository&lt;Order&gt;();      // T becomes Order
var productRepo = new Repository&lt;Product&gt;();  // T becomes Product
</code></pre>
<p>I use generics everywhere in my project even without thinking about it:</p>
<pre><code class="language-csharp">Task&lt;Order?&gt;                  // Task that returns a nullable Order
DbSet&lt;Order&gt;                  // EF Core's generic set for the Order table
IReadOnlyCollection&lt;OrderItem&gt; // read-only collection of OrderItems
List&lt;AddOrderItemRequest&gt;     // list of a specific request type
</code></pre>
<hr>
<h2>Static Classes and Members</h2>
<p>Static means it belongs to the class itself, not to any instance. I call it on the class name, never on an object.</p>
<pre><code class="language-csharp">public static class OrderHelper
{
    public static string FormatOrderId(Guid id) =&gt; $"ORD-{id.ToString()[..8].ToUpper()}";
}

// call without creating an object
string formatted = OrderHelper.FormatOrderId(someGuid);
</code></pre>
<h3>Static property — shared across ALL instances</h3>
<pre><code class="language-csharp">public class Order
{
    public static int TotalOrdersCreated { get; private set; } = 0;

    public Order(Guid customerId)
    {
        TotalOrdersCreated++;   // increments every time a new Order is created
    }
}

var o1 = new Order(id1);
var o2 = new Order(id2);
Console.WriteLine(Order.TotalOrdersCreated);  // 2
</code></pre>
<hr>
<h2>Exception Handling</h2>
<pre><code class="language-csharp">public async Task&lt;Order?&gt; GetOrderById(Guid id)
{
    try
    {
        return await _context.Orders.FindAsync(id);
    }
    catch (SqlException ex)           // specific exception first - always before general
    {
        _logger.LogError(ex, "DB error");
        throw;                        // re-throw after logging, keeps original stack trace
    }
    catch (Exception ex)              // general fallback
    {
        throw new DomainException("Unexpected error fetching order.", ex);
    }
    finally
    {
        // always runs even if exception thrown - good for cleanup like closing connections
    }
}
</code></pre>
<h3>Custom exception hierarchy I built</h3>
<pre><code>Exception                    (C# built-in)
  └── DomainException        (my custom — business rule was violated)
</code></pre>
<h3>Catching specific types in the controller</h3>
<pre><code class="language-csharp">catch (DomainException ex) { return BadRequest(ex.Message); }   // 400 - business rule
catch (Exception ex)       { return StatusCode(500); }          // 500 - unexpected
</code></pre>
<p>In my project I went further and added a global exception handler in <code>Program.cs</code> so I do not need try/catch in every controller action. It catches <code>DomainException</code> and returns 400, everything else returns 500.</p>
<hr>
<h2>Dependency Injection</h2>
<p>Instead of a class creating its own dependencies, they are passed in from outside. This makes classes testable and loosely coupled.</p>
<pre><code class="language-csharp">// WITHOUT DI - tightly coupled, hard to test
public class OrderService
{
    private OrderRepository _repo = new OrderRepository();  // creates its own
}

// WITH DI - loosely coupled, easy to swap in tests
public class OrderService
{
    private readonly IOrderRepository _repo;

    public OrderService(IOrderRepository repo)   // dependency passed in
    {
        _repo = repo;
    }
}
</code></pre>
<h3>Registered in Program.cs</h3>
<pre><code class="language-csharp">builder.Services.AddScoped&lt;IOrderService, OrderService&gt;();
builder.Services.AddScoped&lt;IOrderRepository, OrderRepository&gt;();
</code></pre>
<h3>Lifetimes</h3>

Lifetime | How long it lives
-- | --
Singleton | Entire app lifetime — one instance shared by everyone
Scoped | One per HTTP request — what I use for everything
Transient | New instance every single time it is requested


<p>I use <code>Scoped</code> for all my services because they depend on <code>DbContext</code> which is itself scoped to the request. Injecting a scoped service into a singleton would cause errors — which is exactly what I hit early in the project.</p></body></html><!--EndFragment-->
</body>
</html>