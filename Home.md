# Målpinde


1. Eleven kan skelne mellem override og overload af metoder.  
* Når du arver fra en baseklasse kan du "override" en method, hvilket laver en ny implementering i klassen  
Eksempel i C#
```csharp
class BaseClass
{
    public virtual void Display()
    {
        Console.WriteLine("Base class display");
    }
}

class DerivedClass : BaseClass
{
    public override void Display()
    {
        Console.WriteLine("Derived class display");
    }
}
```

* Et overload er   
Eksempel i C#
```csharp
class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}
```
2. Eleven kan begrunde valget af "access modifiers"/virkefelter.  

3. Eleven kan oprette og implementere et selvudviklet interface.  
4. Eleven kan benytte funktion pointer/callback.  
5. Eleven kan udarbejde UML klassediagrammer.  
7. Eleven kan designe en simpel domænemodel baseret på best practice.  
8. Eleven kan redegøre for betydningen af løs kobling og afhængigheder mellem moduler.  
9. Eleven kan udføre asynkron programmering med threads, herunder anvende forskellige thread klasser.  
10. Eleven kan redegøre for grundlæggende problemstilling med Thread Safety og Atomic State.  
11. Eleven kan benytte frameworkets klasser til asynkron programmering, der håndterer problemerne med Thread Safety og synkronisering.  
12. Eleven kan oprette en multitrådet applikation samt redegøre for potentielle udfordringer i forhold til tråde, herunder dead locks, live locks og data race.  
13. Eleven kan redegøre for mulighederne ved at anvende anonyme metoder og Lambda metoder.  

