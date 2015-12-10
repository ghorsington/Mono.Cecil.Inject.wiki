# Method searching
Most of the time Mono.Cecil is used to work on methods. That is why most of the method searching functionality found in `System.Reflection` was ported to Mono.Cecil.

The following methods are extensions to `TypeDefinition` class found in Mono.Cecil. That means you can call the methods just like if it were part of `TypeDefinition` itself. For example, the following snippet finds a method named `Foo` found in type `Bar` from a pre-loaded assembly.

```csharp
AssemblyDefinition assembly;
// ... assembly is loaded into memory ...

TypeDefinition bar = assembly.MainModule.GetType("Bar");
MethodDefinition foo = bar.GetMethod("Foo");                             // Using the extension method as if it were native
MethodDefinition foo2 = TypeDefinitionExtensions.GetMethod(bar, "Foo");  // This also works
```

## Getting methods with `GetMethod` and `GetMethods`
The most basic extension method is `GetMethod` that only searches for a method with a specified name or/and parameters.
The method comes with the following overrides

```csharp
MethodDefinition[] GetMethods(string methodName);

MethodDefinition GetMethod(string methodName);
MethodDefinition GetMethod(string methodName, params TypeReference[] paramTypes);
MethodDefinition GetMethod(string methodName, params Type[] types);
MethodDefinition GetMethod(string methodname, params string[] types);
```

The `GetMethods` method searches and returns all the methods within a `TypeDefinition` that have the specified name. If no matching methods are found, the method returns an empty array.

If you only need a single method, consider using `GetMethod` that finds the first matching occurrence on `null` if no matches are found. The method comes in two flavours: *name-only* and *name-and-parameters*. The former variant has only a single parameter -- the name of the method to search for. Using the latter version you can also specify the type of the parameters the method should have. Note that
* The order of the parameters must be the same as defined in the method itself
* There are multiple overrides of *name-and-parameters* variant depending on the type of the parameter type they accept. Internally they all return the same method for the same set of parameters.

As an example, consider a type `Bar` that has two methods in it: `Foo()` and `Foo(string foo1, bool foo2)`. The snippet below shows how to use the above methods

```csharp
AssemblyDefinition assembly;
// ... assembly is loaded into memory

TypeDefinition bar = assembly.MainModule.GetType("Bar");

MethodDefinition[] foos = bar.GetMethods("Foo");    // Returns an array of all Foo methods
MethodDefinition foo1 = bar.GetMethod("Foo");       // Returns Foo()

// NOTE: The following methods are all equivalent (they return the same method -- that is Foo(string foo1, bool foo2))
// WAY 1: Using TypeReference from Mono.Cecil
MethodDefinition foo2 = bar.GetMethod("Foo", assembly.MainModule.Import(typeof(string)), assembly.MainModule.Import(typeof(bool));
// WAY 2: Using Type from System
MethodDefinition foo3 = bar.GetMethod("Foo", typeof(string), typeof(bool));
// WAY 3: Using types' string representation
MethodDefinition foo4 = bar.GetMethod("Foo", "System.String", "System.Boolean");

MethodDefintion none = bar.GetMethod("Baz");       // Returns null, since there are no such methods in Bar
```

## Method matching
In addition to getting methods, you can also search for methods that only partially match with the specified parameter types.

The overrides are as follows:

```csharp
MethodDefinition[] MatchMethod(string methodName, params TypeReference[] paramTypes);
MethodDefinition[] MatchMethod(string methodName, params Type[] types);
MethodDefinition[] MatchMethod(string methodName, params string[] types);
```

As you can see, the method signatures are almost the same as those of `GetMethod`. However, there are a few key differences:
* `MatchMethod` returns methods that have **at least** the specfied parameters.
* `MatchMethod` returns all methods that match, which is why it returns an array.

**Note:** The method is order-sensitive! That means that it only matches methods that have the provided parameters in the right order.

As an example, consider a type `Bar` that has methods `Foo(string foo1, bool foo2)`, `Foo(string foo1, int foo2)` and `Foo(int foo1, string foo2)`. The snippet below shows how to use the matching methods. *Here we use only variation, but just as with `GetMethods`, all the variations are the same*.

```csharp
AssemblyDefinition assembly;
// ... assembly is loaded into memory

TypeDefinition bar = assembly.MainModule.GetType("Bar");

MethodDefinition[] foos1 = bar.MatchMethod("Foo", typeof(string));   // Returns Foo(string foo1, bool foo2) and Foo(string foo1, int foo2)
MethodDefinition[] foos2 = bar.MatchMethod("Foo", typeof(int));      // Returns Foo(int foo1, string foo2)
```

# Field searching
Cecil.Inject provides a very small helper to search for member fields. The signature is as follows:

```csharp
FieldDefinition GetField(string memberName);
```

The method merely returns the first field it finds that matches the provided name.

As an example, consider a type `Bar` that has a field `int foo` (the accessibility does not matter). The method can be then used as follows

```csharp
AssemblyDefinition assembly;
// ... assembly is loaded into memory

TypeDefinition bar = assembly.MainModule.GetType("Bar");

FieldDefinition foo = bar.GetField("foo");
```