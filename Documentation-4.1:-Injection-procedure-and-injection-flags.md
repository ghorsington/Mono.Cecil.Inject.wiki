# Injection
Cecil.Inject includes a simple, yet rather versatile, set of methods to inject methods into others. The injection with Cecil.Inject is done as follows:

1. Define the injection method.
2. Load the assemblies with the injection method and the injection target.
4. Get the `MethodDefiniton` for the injection target and the injection method with `GetMethod` (or others).
3. Create an instance of `InjectionDefinition` specifying the methods and additional settings.
4. Call the `Inject` method.

This page describes how to perform all those steps.

## `InjectFlags` and injection method layout
Cecil.Inject allows to configure what information is passed to the injection method and how the injection method should perform method redirection. As you will see later, this is done by specifying a combination of different `InjectFlags`. The flags can be combined with a logical OR operation (`|`).

Below is the generic layout of an injection method that Cecil.Inject supports. 

```csharp
public static <3> MyHook(<1>, <2>, <4>, <5>, <6>, <7>);
```

The number surrounded by arrow brackets (i.e. `<1>`) means that the type of the value that goes in it depends on which `InjectFlags` is specified. 

Next, below there are two tables with all available `InjectFlags`. The first table specifies how to alter the template depending on the chosen flags. The second table contains description for each of the flags.

#### Template table
| `InjectFlags` value | How the template is affected (IF SET)  | How the template is affected (IF NOT SET) |
| --------------------- | ------------ | ------- |
| `None` | `<3>` = `void` | Cannot be unset. |
| `PassTag` | `<1>` = `int`| `<1>` = empty  |
| `PassInvokingInstance` | `<2>` = `T` | `<2>` = empty |
| `ModifyReturn` | `<3>` = `bool`; **if target is static:** `<4>` = empty; **if target not static:** `<4>` = `out T` | `<3>` = `void` |
| `PassLocals` | `<5>` = `ref T_1, ref T_2, ...` | `<5>` = empty |
| `PassFields` | `<6>` = `ref T_1, ref T_2, ...` | `<6>` = empty |
| `PassParametersVal` | `<7>` = `T_1, T_2, ...` | `<7>` = empty |
| `PassParametersRef` | `<7>` = `ref T_1, ref T_2, ...` | `<7>` = empty |

#### Description table

| `InjectFlags` value | Description |
| --------------------- | ------------ |
| `None`|  Nothing is passed to the injection method. The method is simply called when the injection target runs, and the injection method does not alter the execution of the target in any way. |
| `PassTag` | A 32-bit signed integer is passed to the injection method. The value of the tag is specified when performing the injection. Useful if you have the method injection into multiple targets and need to differentiate between the targets that call the injection method. |
| `PassInvokingInstance` | Pass the instance of the type `T` that contains the injection target and that called the injection method. In other words: passes `this` to the injection method. Note that the target method **must not be static**. If the target is static, but this flag is set, Cecil.Inject will handle the error depending on how the injector is created. |
| `ModifyReturn` | Specifies that the injection method is injected by method redirection. The return value of the injection method determines the behaviour of the target: if the injection method returns `true`, the target returns right after running the injection method; if set to `false`, the target continues executing its logic after having returned from the injection method. Moreover, if the target has a return type `T` that is not `void`, the injection method specifies its own custom return value. The custom return value is used only if the injection method itself returns `true`. |
| `PassLocals` | Pass local variables of types `T_1`, `T_2`, etc. found in the injection method itself. Note that the value of them depends on the place where the injection method is injected -- the value might even not be initialized at the time the target calls the injection method. The locals are always passed by reference, which means that you can alter their value and thus change how the target executes its code. |
| `PassFields` | Pass type fields of types `T_1`, `T_2`, etc. found in the type that contains the injection target. Note that the method **must not be static**. If the target is static, but this flag is set, Cecil.Inject will handle the error depending on how the injector is created. |
| `PassParametersVal` | Passes the parameters of types `T_1`, `T_2`, etc. from the injection target. The parameters are passed by value and thus changing them will not alter them in the target method itself. The parameters must be in the same order as in the injection target. *In Cecil.Inject 1.1+* some of the injector creators allow that the injection method doesn't have all of the parameters in its signature (so-called *partial parameter passing*). **Cannot be combined with `PassParametersRef`.**
| `PassParametersRef` | Passes the parameters of types `T_1`, `T_2`, etc. from the injection target . The parameters are passed by reference, which means that changing their values will change the value of the parameters of the target method. The parameters must be in the same order as in the injection target. *In Cecil.Inject 1.1+* some of the injector creators allow that the injection method doesn't have all of the parameters in its signature (so-called *partial parameter passing*). **Cannot be combined with `PassParametersVal`.** |
| `All_Val` | Shorthand for flag combination `PassTag | PassInvokingInstance | PassLocals | PassFields | PassParametersVal`. |
| `All_Ref` | Shorthand for flag combination `PassTag | PassInvokingInstance | PassLocals | PassFields | PassParametersRef`. |

Some important things to consider:  
* **All hooks must always be public and static.**
* The injection flags only specify **what types** are inserted in the template. The name of the parameters of the injection method are not important.
* If the injection target has generic parameters and `PassParameters(Val/Ref)` is set, the injection method **must have the same generic types specified**. Moreover, **the type names must be the same**.
* Setting some flags may result in errors when using injector creators! For instance setting the `PassFields` on a static method or setting `PassParametersVal | PassParametersRef` will result in Cecil.Inject either throwing an exception or returning a `null` for an injector.
* `None` flag is always set! That way the return type of the injection method is always `void` except maybe when using the `ModifyReturn` flag.

As an example let us consider a few hooks and which `InjectFlags` value they statisfy.

##### Example 1
One needs a hook that is simply called every time the target is called. The hook does not need any parameters, tags, locals, fields nor instances. Thus the injection flag is `InjectFlags.None` and the hook is
```csharp
public static void MyHook();
```
According to the template `<3>` = `void` and the rest is empty.

##### Example 2
One needs a hook for the method `Foo(int v1, string v2)` found in `Bar` class. The hook needs `this` value from the target method and the method's parameters by value. Thus the injection flag is `InjectFlags.PassInvokingInstance | InjectFlags.PassParametersByVal` and the hook itself is
```csharp
public static void MyHook2(Bar self, int v1, string v2);
```
Here the template is `<2>` = `Bar`, `<3>` = `void`, `<7>` = `int, string` and the rest is empty.

##### Example 3
One needs a hook for the method `T[] Foo<T>(List<T> v1, byte[] v2, byte v3)` found in the class `Bar`. The hooks needs `this` value, class field `uint barField` and the target's parameters. The hook should also be injected by method redirection. Thus the injection flag is `InjectFlags.PassInvokingInstance | InjectFlags.ModifyReturn | InjectFlags.PassFields | InjectFlags.PassParametersVal` and the hook's signature is
```csharp
public static bool MyHook3<T>(Bar self, out T[] ret, ref uint barField, List<T> v1, byte[] v2, byte v3);
```
Here the template is `<2>` = `Bar`, `<3>` = `bool`, `<4>` = `out T[]`, `<6>` = `ref uint`, `<7>` = `List<T>, byte[], byte`.