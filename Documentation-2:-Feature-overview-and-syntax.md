# Feature overview
As its name stands, Cecil.Inject is an extension to Mono.Cecil that mainly provides means for method injection. However, unlike attribute-based "static" injection libraries, Cecil.Inject does not encapsulate or hide the patching process itself -- quite the opposite, in fact. This library is made to introduce a multitude of miscellaneous functionality to make Mono.Cecil more similar to Reflection. That being said, if you are familiar with how to use .NET's reflection library, using Mono.Cecil + Cecil.Inject will be a breeze. You can think of Mono.Cecil as System.Reflection, but with all the properties and methods being set-and-get (as opposed to mostly get-only when using reflection). The aim of Cecil.Inject is to bring the same syntactic sugar found in .NET's reflection library to Mono.Cecil -- that, and provide a simple method injection functionality. 

The core features can be divided in the following areas.

## Methods ported from `System.Reflection`
Important functionality, such as `GetMethods`, `GetMethod` and `GetField`, are moved to Mono.Cecil. The methods have the same signatures and the same functionality. Note that methods with `BindingFlags` in them were not ported, as they are not deemed needed. Also, for obvious reasons, none of the invoking or instance creation methods were ported either.

## Method injection and access manipulation
As a neat little feature, Cecil.Inject provides very simple method injection. The functionality consists of the core class `InjectionDefinition`, the injection options specified in `InjectFlags` and a panoply of helper methods, like `InjectWith`, `GetInjector` and `GetInjectionMethod`.

Furthermore to make common operations with Mono.Cecil easy, `ChangeAccess` method encapsulates all common operations to make any class or its member public or private.

## Minor helpers
While Mono.Cecil has an `Import` method to resolve all the types provided by .NET's reflection libraries, Cecil.Inject provides minor sugar to import types into Mono.Cecil. In addition, a helper method to create "dummy generic" types is provided.

Cecil.Inject also add other minor functionality, like assembly loading, collection slicing and IL instruction copying/replacing.