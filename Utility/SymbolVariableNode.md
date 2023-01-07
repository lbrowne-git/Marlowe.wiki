[`< Back`](./)

---

# SymbolVariableNode

Namespace: Marlowe.Utilities

An element containg properties about variables and methods calls. Allows for extension by different languages to meet their syntax.

```csharp
public class SymbolVariableNode : SymbolNode, ISymbolNode
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [SymbolNode](./marlowe.utilities.symbolnode) → [SymbolVariableNode](./marlowe.utilities.symbolvariablenode)<br>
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

## Constructors

### **SymbolVariableNode()**

```csharp
public SymbolVariableNode()
```

---

[`< Back`](./)
