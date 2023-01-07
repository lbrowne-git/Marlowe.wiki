[`< Back`](./)

---

# WriteLogger

Namespace: Marlowe.Logger

Allows For the writing of logging information to a specified file or defaults to a file in the build location.
 Implements [ILogger](./marlowe.logger.ilogger).

```csharp
public class WriteLogger : ILogger
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [WriteLogger](./marlowe.logger.writelogger)<br>
Implements [ILogger](./marlowe.logger.ilogger)

## Constructors

### **WriteLogger(Levels)**

```csharp
public WriteLogger(Levels lvl)
```

#### Parameters

`lvl` [Levels](./marlowe.logger.ilogger.levels)<br>

### **WriteLogger(Levels, String)**

```csharp
public WriteLogger(Levels level, string dir)
```

#### Parameters

`level` [Levels](./marlowe.logger.ilogger.levels)<br>

`dir` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **WriteHeader(String)**

```csharp
public void WriteHeader(string heading)
```

#### Parameters

`heading` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **WriteHeader(String, Levels)**

```csharp
public void WriteHeader(string heading, Levels level)
```

#### Parameters

`heading` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`level` [Levels](./marlowe.logger.ilogger.levels)<br>

### **WriteContent(String)**

```csharp
public void WriteContent(string content)
```

#### Parameters

`content` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **WriteContent(String, Levels)**

```csharp
public void WriteContent(string content, Levels level)
```

#### Parameters

`content` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`level` [Levels](./marlowe.logger.ilogger.levels)<br>

### **LogSymbolTable(SymbolTable)**

```csharp
public void LogSymbolTable(SymbolTable symbolTable)
```

#### Parameters

`symbolTable` [SymbolTable](./marlowe.utilities.symboltable)<br>

### **WriteSymbolNode(IDictionary&lt;String, SymbolNode&gt;, String)**

```csharp
public void WriteSymbolNode(IDictionary<string, SymbolNode> dictonary, string header)
```

#### Parameters

`dictonary` [IDictionary&lt;String, SymbolNode&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2)<br>

`header` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **WriteClassTable(SymbolTable)**

```csharp
public void WriteClassTable(SymbolTable symbolTable)
```

#### Parameters

`symbolTable` [SymbolTable](./marlowe.utilities.symboltable)<br>

### **WriteFunctionNode(IDictionary&lt;String, SymbolFunctionNode&gt;, String)**

```csharp
public void WriteFunctionNode(IDictionary<string, SymbolFunctionNode> dictonary, string header)
```

#### Parameters

`dictonary` [IDictionary&lt;String, SymbolFunctionNode&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2)<br>

`header` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
