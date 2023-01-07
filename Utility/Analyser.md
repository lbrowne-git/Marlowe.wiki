[`< Back`](./)

---

# Analyser

Namespace: Marlowe.Utilities

An intermediary layer for all  Lexers and Parsers. It provides connections to abstract implementation of ANTLR4's run time libraries, which can be used to extend this analyser for any language built this way.

```csharp
public abstract class Analyser
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Analyser](./marlowe.utilities.analyser)

## Properties

### **Stream**

```csharp
public AntlrInputStream Stream { get; set; }
```

#### Property Value

AntlrInputStream<br>

### **Lexer**

to be substituted with any ANTLR generated Lexers.

```csharp
public Lexer Lexer { get; set; }
```

#### Property Value

Lexer<br>

### **Parser**

to be substituted with any ANTLR generated parsers.

```csharp
public Parser Parser { get; set; }
```

#### Property Value

Parser<br>

### **Visitor**

to be substituted with any ANTLR generated visitors.

```csharp
public IParseTreeVisitor<object> Visitor { get; set; }
```

#### Property Value

IParseTreeVisitor&lt;Object&gt;<br>

### **CommonTokenStream**

```csharp
public CommonTokenStream CommonTokenStream { get; set; }
```

#### Property Value

CommonTokenStream<br>

---

[`< Back`](./)
