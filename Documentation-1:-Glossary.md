# Glossary
The purpose of this page is to introduce the main definitions used and discussed in the documentation of Cecil.Inject.

Word (synonyms in parentheses)  | Definition
------------- | -------------
**injection** (method injection)  | The process of inserting a call to a static method into another method.
**injector** | An instance of `InjectionDefinition` that performs the injection.
**injector creator** | A method that creates an injector.
**injection target** (target, hook target) | A method (or a class) that is being injected into.
**injection method** (hook, hook method)  | A static method that will be called by the injection target.
**method redirection** | A special injection in which the injection method can replace the target method's return value or prevent the target's code from executing.
