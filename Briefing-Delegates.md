_Delegate is a type to encapsulate method(s), Like the function pointers./ **A Place holder for Method(s)**_

_Delegate encapsulate a reference to a method inside a delegate object. It Provides an Advantage of **Abstraction** as, delegate object in code can call the referenced method, without knowledge at compile time **which methods will be invoked**._

_When Multiple Methods attached to the Delegate, a Delegate is called Multi cast Delegate._

**Note:**_Delegates can hold the reference of static and instance Methods_
## Delegate are used in a sequence of steps.

1. Declaration
2. Instantiation
3. Invocation

### Declaration
_syntax:_ [access_Modifier] delegate void <delegate_Name> ([argument_list])

    public delegate delegate void delegateName(string message);
    static void display(string Message)
    {
      print(Message);
    )

### Instantiation
_syntax:_ 

[delegate_Name] delegate_Instance = MethodName1 <+> MethodName2 <-> MethodName1

delegate_Instance += MethodName1

delegate_Instance -= MethodName1

[delegate_Name] delegate_Instance = new [delegate_Name]_(MethodName)_

// Instantiate Del by using an anonymous method.

    Del del3 = delegate(string name)
    { Console.WriteLine("Notification received for: {0}", name); };

// Instantiate Del by using a lambda expression.
    
`Del del4 = name =>  { Console.WriteLine("Notification received for: {0}", name); };`
    
    using System;

    // Define a custom delegate that has a string parameter and returns void.
    delegate void CustomDel(string s);

    class TestClass
    {
    // Define two methods that have the same signature as CustomDel.
    static void Hello(string s)
    {
        System.Console.WriteLine("  Hello, {0}!", s);
    }

    static void Goodbye(string s)
    {
        System.Console.WriteLine("  Goodbye, {0}!", s);
    }

    static void Main()
    {
        // Declare instances of the custom delegate.
        CustomDel hiDel, byeDel, multiDel, multiMinusHiDel;

        // In this example, you can omit the custom delegate if you 
        // want to and use Action<string> instead.
        //Action<string> hiDel, byeDel, multiDel, multiMinusHiDel;

        // Create the delegate object hiDel that references the
        // method Hello.
        hiDel = Hello;

        // Create the delegate object byeDel that references the
        // method Goodbye.
        byeDel = Goodbye;

        // The two delegates, hiDel and byeDel, are combined to 
        // form multiDel. 
        multiDel = hiDel + byeDel;

        // Remove hiDel from the multicast delegate, leaving byeDel,
        // which calls only the method Goodbye.
        multiMinusHiDel = multiDel - hiDel;

        Console.WriteLine("Invoking delegate hiDel:");
        hiDel("A");
        Console.WriteLine("Invoking delegate byeDel:");
        byeDel("B");
        Console.WriteLine("Invoking delegate multiDel:");
        multiDel("C");
        Console.WriteLine("Invoking delegate multiMinusHiDel:");
        multiMinusHiDel("D");
    }
    }
    
    /* Output:

    Invoking delegate hiDel:
      Hello, A!

    Invoking delegate byeDel:
      Goodbye, B!

    Invoking delegate multiDel:
      Hello, C!
      Goodbye, C!

    Invoking delegate multiMinusHiDel:
      Goodbye, D! 
    */

### Invocation

## Advantages:
* **Abstraction** by _Multiple Methods can be invoked by simple invocation of Delegate._
* Perform Call Backs

## Disadvantages:
* A delegate instance may be accidentally overwritten. As there is no restriction on use of **Assignment Operator** which can result in over write of reference method.
  * Code Snippet:
    ```
    delegate_Instance = Method01;

    delegate_Instance += Method21;

    delegate_Instance += Method22;

    delegate_Instance = Method2; 

    //It should be like-> delegate_Instance += Method2;
_As a Result all the previous reference are lost_
* Can violate Encapsulation, As delegate can be called Any where.(fix is Using [Events]())
[Why to Use](https://buildplease.com/pages/why-delegates/):

Insecure, As can be accessed outside Class. Solution: Events

When to use