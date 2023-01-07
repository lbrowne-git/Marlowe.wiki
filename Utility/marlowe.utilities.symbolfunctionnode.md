# SymbolFunctionNode

Namespace: Marlowe.Utilities

Allows for the storing of a function paramaters as well as extending the [SymbolVariableNode](./marlowe.utilities.symbolvariablenode.md).

```csharp
public class SymbolFunctionNode : SymbolNode, ISymbolNode
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [SymbolNode](./marlowe.utilities.symbolnode.md) → [SymbolFunctionNode](./marlowe.utilities.symbolfunctionnode.md)<br>
Implements [ISymbolNode](./marlowe.utilities.isymbolnode.md)

## Fields

### **Paramaters**

```csharp
public IDictionary<string, SymbolNode> Paramaters;
```

## Properties

### **Variable**

The  representation of the value taken after the assignment call.

```csharp
public object Variable { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **Namespace**

```csharp
public string Namespace { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **ClassName**

```csharp
public string ClassName { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Accessibility**

```csharp
public string Accessibility { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **ClassType**

```csharp
public Type ClassType { get; set; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **RuleContext**

```csharp
public ParserRuleContext RuleContext { get; set; }
```

#### Property Value

ParserRuleContext<br>

## Constructors

### **SymbolFunctionNode()**

```csharp
public SymbolFunctionNode()
```

## Methods

### **ToString()**

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
