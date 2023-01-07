[`< Back`](./)

---

# SymbolTable

Namespace: Marlowe.Utilities

Returns an  class containing collections of [ISymbolNode](./marlowe.utilities.isymbolnode)s with different class properties.

```csharp
public abstract class SymbolTable
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [SymbolTable](./marlowe.utilities.symboltable)

## Fields

### **Variables**

```csharp
public Dictionary<string, SymbolNode> Variables;
```

### **Functions**

```csharp
public Dictionary<string, SymbolFunctionNode> Functions;
```

### **Directives**

```csharp
public Dictionary<string, SymbolNode> Directives;
```

## Methods

### **SearchSymbolTable(String)**

```csharp
public SymbolNode SearchSymbolTable(string key)
```

#### Parameters

`key` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **SearchSymbolTable(String, String)**

```csharp
public SymbolNode SearchSymbolTable(string key, string className)
```

#### Parameters

`key` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`className` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **GatherNamespaces()**

```csharp
public List<string> GatherNamespaces()
```

#### Returns

[List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **GatherClasses()**

```csharp
public List<string> GatherClasses()
```

#### Returns

[List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **SortSymbolTableToClassTables()**

```csharp
public List<SymbolTable> SortSymbolTableToClassTables()
```

#### Returns

[List&lt;SymbolTable&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

---

[`< Back`](./)
