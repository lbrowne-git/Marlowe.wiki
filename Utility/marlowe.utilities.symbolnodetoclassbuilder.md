# SymbolNodeToClassBuilder

Namespace: Marlowe.Utilities

Dynamically creates classes out of [ISymbolNode](./marlowe.utilities.isymbolnode.md)s this is taken from stackoverflow.

```csharp
public static class SymbolNodeToClassBuilder
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [SymbolNodeToClassBuilder](./marlowe.utilities.symbolnodetoclassbuilder.md)

## Methods

### **CreateNewObject(SymbolTable)**

Defines a class by making use off the  library and the context gathered by the collections contained in a [SymbolTable](./marlowe.utilities.symboltable.md).

```csharp
public static object CreateNewObject(SymbolTable symbolTable)
```

#### Parameters

`symbolTable` [SymbolTable](./marlowe.utilities.symboltable.md)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
A new object of the class type provided by the .
