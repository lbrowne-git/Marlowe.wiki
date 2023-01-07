[`< Back`](./)

---

# ILogger

Namespace: Marlowe.Logger

Logging , extendable for use by different logging systems. Provides access to the  for debug purposes.

```csharp
public interface ILogger
```

## Methods

### **WriteHeader(String)**

```csharp
void WriteHeader(string heading)
```

#### Parameters

`heading` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **WriteHeader(String, Levels)**

```csharp
void WriteHeader(string heading, Levels level)
```

#### Parameters

`heading` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`level` [Levels](./marlowe.logger.ilogger.levels)<br>

### **WriteContent(String)**

```csharp
void WriteContent(string content)
```

#### Parameters

`content` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **WriteContent(String, Levels)**

```csharp
void WriteContent(string content, Levels level)
```

#### Parameters

`content` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`level` [Levels](./marlowe.logger.ilogger.levels)<br>

### **LogSymbolTable(SymbolTable)**

```csharp
void LogSymbolTable(SymbolTable symbolTable)
```

#### Parameters

`symbolTable` [SymbolTable](./marlowe.utilities.symboltable)<br>

### **WriteSymbolNode(IDictionary&lt;String, SymbolNode&gt;, String)**

```csharp
void WriteSymbolNode(IDictionary<string, SymbolNode> dictonary, string header)
```

#### Parameters

`dictonary` [IDictionary&lt;String, SymbolNode&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2)<br>

`header` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **WriteClassTable(SymbolTable)**

```csharp
void WriteClassTable(SymbolTable symbolTable)
```

#### Parameters

`symbolTable` [SymbolTable](./marlowe.utilities.symboltable)<br>

### **WriteFunctionNode(IDictionary&lt;String, SymbolFunctionNode&gt;, String)**

```csharp
void WriteFunctionNode(IDictionary<string, SymbolFunctionNode> dictonary, string header)
```

#### Parameters

`dictonary` [IDictionary&lt;String, SymbolFunctionNode&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2)<br>

`header` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
