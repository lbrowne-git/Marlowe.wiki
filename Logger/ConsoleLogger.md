[`< Back`](./)

---

# ConsoleLogger

Namespace: Marlowe.Logger

Allows For the writing of logging information to the console.
 Implements [ILogger](./marlowe.logger.ilogger).

```csharp
public class ConsoleLogger : ILogger
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ConsoleLogger](./marlowe.logger.consolelogger)<br>
Implements [ILogger](./marlowe.logger.ilogger)

## Constructors

### **ConsoleLogger(Levels)**

```csharp
public ConsoleLogger(Levels levels)
```

#### Parameters

`levels` [Levels](./marlowe.logger.ilogger.levels)<br>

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

### **LogSymbolTable(SymbolTable, String)**

```csharp
public void LogSymbolTable(SymbolTable symbolTable, string heading)
```

#### Parameters

`symbolTable` [SymbolTable](./marlowe.utilities.symboltable)<br>

`heading` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **WriteClassTable(SymbolTable)**

Analyses a [SymbolTable](./marlowe.utilities.symboltable) and ouputs class information about a class.

```csharp
public void WriteClassTable(SymbolTable symbolTable)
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

### **WriteFunctionNode(IDictionary&lt;String, SymbolFunctionNode&gt;, String)**

```csharp
public void WriteFunctionNode(IDictionary<string, SymbolFunctionNode> dictonary, string header)
```

#### Parameters

`dictonary` [IDictionary&lt;String, SymbolFunctionNode&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2)<br>

`header` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

---

[`< Back`](./)
