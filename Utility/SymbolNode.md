[`< Back`](./)

---

# SymbolNode

Namespace: Marlowe.Utilities

An  node element containg properties about variables and methods calls. Allows for extension by different languages to meet their syntax.

```csharp
public abstract class SymbolNode : ISymbolNode
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [SymbolNode](./marlowe.utilities.symbolnode)<br>
Implements [ISymbolNode](./marlowe.utilities.isymbolnode)

**Remarks:**

Extends [ISymbolNode](./marlowe.utilities.isymbolnode)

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

## Methods

### **HandleArthimatic(ParserRuleContext[], String)**

```csharp
public void HandleArthimatic(ParserRuleContext[] multiplicative_expressionContexts, string arthmatic)
```

#### Parameters

`multiplicative_expressionContexts` ParserRuleContext[]<br>

`arthmatic` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **ToString()**

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
