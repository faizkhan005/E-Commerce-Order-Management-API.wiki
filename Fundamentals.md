<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Fundamentals</h1>
<hr>
<h2>Classes and Objects</h2>
<p>A class is a blueprint. An object is an instance of that blueprint.</p>
<pre><code class="language-csharp">public class Order
{
    public Guid OrderID { get; private set; } = Guid.NewGuid();
}

Order myOrder = new Order(customerId); // object created from class
</code></pre>
<p>In my project, <code>Order</code>, <code>OrderItem</code>, <code>Product</code>, and <code>Customer</code> are all classes. Each time I call <code>new Order()</code>, I get a new object in memory.</p>
<hr>
<h2>Constructors</h2>
<p>A constructor is a special method that runs when an object is created. I use it to enforce required fields from the start so an object can never exist in an invalid state.</p>
<pre><code class="language-csharp">public class Order
{
    public Order(Guid customerId)       // constructor
    {
        if (customerId == Guid.Empty)
            throw new DomainException("Customer ID required.");
        CustomerID = customerId;
    }
}

Order o = new Order(Guid.Empty);  // throws immediately
Order o = new Order(someGuid);    // works
</code></pre>
<h3>Constructor overloading</h3>
<p>Multiple constructors with different parameters. The compiler picks the right one based on what I pass in.</p>
<pre><code class="language-csharp">public class Product
{
    public Product(string name) { Name = name; }
    public Product(string name, decimal price) { Name = name; Price = price; }
}

var p1 = new Product("Shoes");           // first constructor
var p2 = new Product("Shoes", 49.99m);   // second constructor
</code></pre>
<p>I used this in my <code>DomainException</code> class — three constructors, each accepting different arguments.</p>
<hr>
<h2>Access Modifiers</h2>
<p>Controls who can see and use a member.</p>

Modifier | Who can access
-- | --
public | Anyone
private | Only this class
protected | This class and child classes
internal | Only within this project


<pre><code class="language-csharp">public class Order
{
    public Guid OrderID { get; private set; }    // readable everywhere, settable only here
    private List&lt;OrderItem&gt; _items = [];          // only Order can touch this
    protected decimal CalculateTax() { ... }      // Order and subclasses only
}
</code></pre>
<p>In my project all entities use public properties with private setters. <code>_orderItems</code> is private so outside code cannot add to it directly.</p>
<hr>
<h2>Properties vs Fields</h2>
<p>A field is raw variable storage. A property is controlled access to a value.</p>
<pre><code class="language-csharp">public class Product
{
    private decimal _price;         // field - raw storage

    public decimal Price            // property - controlled access
    {
        get =&gt; _price;
        set
        {
            if (value &lt; 0) throw new Exception("Price cannot be negative.");
            _price = value;
        }
    }
}
</code></pre>
<h3>Auto properties (shorthand when no logic needed)</h3>
<pre><code class="language-csharp">public string Name { get; set; }                // compiler generates backing field
public string Name { get; private set; }        // read anywhere, set only here
public decimal LineTotal =&gt; Qty * ListPrice;    // computed - no setter at all
</code></pre>
<p>In my project <code>LineTotal</code> is a computed property. It calculates <code>Qty * ListPrice</code> on the fly and is never stored in the database.</p></body></html><!--EndFragment-->
</body>
</html>