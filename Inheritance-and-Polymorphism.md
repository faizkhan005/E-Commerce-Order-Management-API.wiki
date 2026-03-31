<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Inheritance and Polymorphism</h1>
<hr>
<h2>Inheritance</h2>
<p>A child class inherits all fields and methods from a parent class and can add its own on top.</p>
<pre><code class="language-csharp">public class Exception                   // parent (built into C#)
{
    public string Message { get; }
    public Exception(string message) { ... }
}

public class DomainException : Exception // child - inherits Message
{
    public DomainException(string message) : base(message) { }
    //                                       ^ calls parent constructor
}

throw new DomainException("Order is cancelled.");
// .Message works because it is inherited from Exception
</code></pre>
<p>I built this — <code>DomainException</code> inherits from <code>Exception</code>. It gets everything <code>Exception</code> already has and just adds a meaningful name so I can catch business rule violations separately from technical errors.</p>
<hr>
<h2>this vs base</h2>
<p><code>this</code> refers to the current object.
<code>base</code> refers to the parent class.</p>
<pre><code class="language-csharp">public class Animal
{
    public string Name { get; set; }
    public Animal(string name) { Name = name; }
    public virtual string Speak() =&gt; "...";
}

public class Dog : Animal
{
    public string Breed { get; set; }

    public Dog(string name, string breed) : base(name)  // base = Animal(name)
    {
        this.Breed = breed;   // "this" = current Dog object
    }

    public override string Speak()
    {
        return base.Speak() + " Woof!";  // base.Speak() = Animal's version first
    }
}
</code></pre>
<h3>When I use "this"</h3>
<p>When a parameter name matches a field name and I need to be explicit:</p>
<pre><code class="language-csharp">public class OrderItem
{
    private int qty;
    public OrderItem(int qty)
    {
        this.qty = qty;   // "this.qty" = field, "qty" = the parameter
    }
}
</code></pre>
<h3>When I use "base"</h3>
<p>In my <code>DomainException</code> constructors to pass the message up to <code>Exception</code>:</p>
<pre><code class="language-csharp">public DomainException(string message) : base(message) { }
public DomainException(string message, Exception inner) : base(message, inner) { }
</code></pre>
<hr>
<h2>Method Overriding</h2>
<p>Child class replaces the parent's method with its own version.
Parent marks method as <code>virtual</code>. Child uses <code>override</code>.</p>
<pre><code class="language-csharp">public class Shape
{
    public virtual double Area() =&gt; 0;   // virtual = can be overridden
}

public class Circle : Shape
{
    public double Radius { get; set; }
    public override double Area() =&gt; Math.PI * Radius * Radius;  // replaces parent
}

public class Rectangle : Shape
{
    public double Width, Height;
    public override double Area() =&gt; Width * Height;
}

Shape s = new Circle { Radius = 5 };
s.Area();  // calls Circle's version, not Shape's
</code></pre>
<p>In my project <code>FakePaymentGateway</code> and any real gateway both implement <code>IPaymentGateway</code>. The service does not care which one it gets — it just calls <code>ProcessPayment()</code> and the correct version runs.</p>
<hr>
<h2>Method Overloading</h2>
<p>Same method name, different parameters. The compiler picks the right one.
No inheritance needed — this happens within the same class.</p>
<pre><code class="language-csharp">public class Calculator
{
    public int Add(int a, int b) =&gt; a + b;
    public double Add(double a, double b) =&gt; a + b;       // different types
    public int Add(int a, int b, int c) =&gt; a + b + c;     // different count
}

var calc = new Calculator();
calc.Add(1, 2);          // first
calc.Add(1.5, 2.5);      // second
calc.Add(1, 2, 3);       // third
</code></pre>
<p>I use this in <code>DomainException</code> — three constructors, each accepting different arguments:</p>
<pre><code class="language-csharp">public DomainException() : base() { }
public DomainException(string message) : base(message) { }
public DomainException(string message, Exception inner) : base(message, inner) { }

throw new DomainException();                    // first
throw new DomainException("Bad input");         // second
throw new DomainException("Bad input", ex);     // third
</code></pre>
<hr>
<h2>Overriding vs Overloading — quick rule</h2>

  | Overriding | Overloading
-- | -- | --
Parameters | Same | Different
Classes | Parent and child | Same class
Keyword | virtual + override | None needed
Purpose | Replace parent behavior | Handle different inputs

</body></html><!--EndFragment-->
</body>
</html>