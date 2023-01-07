# SemanticAnalyser

Namespace: Marlowe.Utilities

```csharp
public class SemanticAnalyser
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [SemanticAnalyser](./marlowe.utilities.semanticanalyser.md)

## Properties

### **Logger**

```csharp
public static ILogger Logger { get; set; }
```

#### Property Value

[ILogger](./marlowe.logger.ilogger.md)<br>

## Constructors

### **SemanticAnalyser()**

```csharp
public SemanticAnalyser()
```

## Methods

### **OperationExpression(SymbolNode, SymbolNode, Operators)**

Using LR parsing this function checks if two nodes are off the same primative type and performs an operation merging both of these expressions.

```csharp
public static SymbolNode OperationExpression(SymbolNode LNode, SymbolNode RNode, Operators OP)
```

#### Parameters

`LNode` [SymbolNode](./marlowe.utilities.symbolnode.md)<br>
The Left-hand expression, which the operation is happening to.

`RNode` [SymbolNode](./marlowe.utilities.symbolnode.md)<br>
 The Right-hand expression, which is performing an action against the left-hand node.

`OP` [Operators](./marlowe.utilities.semanticanalyser.operators.md)<br>
 A Operation provided by the SemanticAnalyser to be used by this function.

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode.md)<br>
A new  comprising of the input Left and Right

### **IsNumericType(Object)**

Determines if an object is capable of numeric computation. 
 Through converting the object to type double and using the value in an equation.

```csharp
public static bool IsNumericType(object t)
```

#### Parameters

`t` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
An object of generic type.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
True if the input object is capable of numeric computation False if it is not or if null

### **IsCorrectVariableType(SymbolNode)**

Determines if an object stored in a SymbolNode is the type it was declared as.

```csharp
public static bool IsCorrectVariableType(SymbolNode sn)
```

#### Parameters

`sn` [SymbolNode](./marlowe.utilities.symbolnode.md)<br>
A SymbolNode with a variable and type.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
 if the input object is the specified type.  if it is not or if null.

### **LogicalOperationExpression(SymbolNode, SymbolNode, Logical)**

```csharp
public static SymbolNode LogicalOperationExpression(SymbolNode lNode, SymbolNode rNode, Logical logic)
```

#### Parameters

`lNode` [SymbolNode](./marlowe.utilities.symbolnode.md)<br>

`rNode` [SymbolNode](./marlowe.utilities.symbolnode.md)<br>

`logic` [Logical](./marlowe.utilities.semanticanalyser.logical.md)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode.md)<br>

### **IsStringLiteral(String)**

```csharp
public static bool IsStringLiteral(string text)
```

#### Parameters

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **GatherContextType(String)**

Determines if a value is number, bool or string and returns that type.

```csharp
public static Type GatherContextType(string expression)
```

#### Parameters

`expression` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

**Remarks:**

This isn't really an concrete solution to determining a type on the fly but it works as an error handler.

### **IsBooleanLiteral(Object)**

Parsers an object to determinf it is a boolean

```csharp
public static bool IsBooleanLiteral(object t)
```

#### Parameters

`t` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
a true or false if the object is a boolean or not

### **ReturnObjectOfType(Object, Type)**

```csharp
public static object ReturnObjectOfType(object obj, Type type)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
