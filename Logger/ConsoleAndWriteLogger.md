[`< Back`](./)

---

# ConsoleAndWriteLogger

Namespace: Marlowe.Logger

Acts as a controller for both [ConsoleLogger](./marlowe.logger.consolelogger) and [WriteLogger](./marlowe.logger.writelogger).
 Implements [ILogger](./marlowe.logger.ilogger).

```csharp
public class ConsoleAndWriteLogger : ILogger
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ConsoleAndWriteLogger](./marlowe.logger.consoleandwritelogger)<br>
Implements [ILogger](./marlowe.logger.ilogger)

## Constructors

### **ConsoleAndWriteLogger(Levels)**

```csharp
public ConsoleAndWriteLogger(Levels level)
```

#### Parameters

`level` [Levels](./marlowe.logger.ilogger.levels)<br>

## Methods

### **LogSymbolTable(SymbolTable)**

```csharp
public void LogSymbolTable(SymbolTable symbolTable)
```

#### Parameters

`symbolTable` [SymbolTable](./marlowe.utilities.symboltable)<br>

### **WriteClassTable(SymbolTable)**

```csharp
public void WriteClassTable(SymbolTable symbolTable)
```

#### Parameters

`symbolTable` [SymbolTable](./marlowe.utilities.symboltable)<br>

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

### **WriteFunctionNode(IDictionary&lt;String, SymbolFunctionNode&gt;, String)**

```csharp
public void WriteFunctionNode(IDictionary<string, SymbolFunctionNode> dictonary, string header)
```

#### Parameters

`dictonary` [IDictionary&lt;String, SymbolFunctionNode&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2)<br>

`header` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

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

### **WriteSymbolNode(IDictionary&lt;String, SymbolNode&gt;, String)**

```csharp
public void WriteSymbolNode(IDictionary<string, SymbolNode> dictonary, string header)
```

#### Parameters

`dictonary` [IDictionary&lt;String, SymbolNode&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2)<br>

`header` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
