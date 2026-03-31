<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Abstractions</h1>
<hr>
<h2>Abstract Classes</h2>
<p>A class I cannot create directly. It must be inherited. It can have both complete methods and abstract methods that have no body and must be implemented by the child.</p>
<pre><code class="language-csharp">public abstract class Notification             // cannot do: new Notification()
{
    public string Message { get; set; }

    public void Log() =&gt; Console.WriteLine(Message);  // has body - usable as-is

    public abstract void Send();                       // no body - child must implement
}

public class EmailNotification : Notification
{
    public override void Send()                        // MUST implement this
    {
        Console.WriteLine($"Email: {Message}");
    }
}

public class SmsNotification : Notification
{
    public override void Send()
    {
        Console.WriteLine($"SMS: {Message}");
    }
}
</code></pre>
<p>Use an abstract class when related classes share some logic but each needs its own version of certain behavior.</p>
<hr>
<h2>Interfaces</h2>
<p>A contract with no implementation — just method signatures. Any class that implements it must provide all the methods.</p>
<pre><code class="language-csharp">public interface IPaymentGateway
{
    Task&lt;bool&gt; ProcessPayment(Guid orderId, decimal amount);
}

public class FakePaymentGateway : IPaymentGateway
{
    public Task&lt;bool&gt; ProcessPayment(Guid orderId, decimal amount)
        =&gt; Task.FromResult(true);   // always succeeds in tests
}
</code></pre>
<p>A class can implement multiple interfaces — unlike inheritance where only one parent is allowed:</p>
<pre><code class="language-csharp">public class OrderService : IOrderService, IDisposable
{
    public void Dispose() { ... }
}
</code></pre>
<p>In my project I built six interfaces: <code>IOrderService</code>, <code>IOrderRepository</code>, <code>IPaymentGateway</code>, <code>IInventoryService</code>, <code>INotificationService</code>, <code>IProductRepository</code>. Each one is a boundary — the service layer depends on the abstraction, not the concrete implementation.</p>
<hr>
<h2>Interface vs Abstract Class — when to use which</h2>

  | Interface | Abstract class
-- | -- | --
Think of it as | What a class can do | What a class is
Implementation | None | Can have some
Multiple allowed | Yes | No — one parent only
Use when | Unrelated classes share behavior | Related classes share base logic


<p><strong>Example:</strong> <code>IPaymentGateway</code> is an interface because <code>FakePaymentGateway</code> and <code>StripeGateway</code> are completely unrelated classes that happen to share the same behavior. If they shared implementation logic, an abstract class would be the right choice.</p>
<hr>
<h2>Sealed Classes</h2>
<p>Prevents any other class from inheriting it.</p>
<pre><code class="language-csharp">public sealed class OrderConfirmation
{
    public Guid OrderId { get; set; }
    public string Message { get; set; }
}

public class ExtendedConfirmation : OrderConfirmation { }  // ERROR - cannot inherit
</code></pre>
<h3>When to use sealed</h3>
<ul>
<li>The class is complete and should not be extended</li>
<li>Security sensitive — prevent someone from overriding critical behavior</li>
<li>Performance — the runtime can optimize sealed classes slightly</li>
</ul>
<h3>Sealed method</h3>
<p>Prevents a specific method from being overridden further down the inheritance chain:</p>
<pre><code class="language-csharp">public class BaseOrder
{
    public virtual void Validate() { }
}

public class Order : BaseOrder
{
    public sealed override void Validate() { }   // no child of Order can override this
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>