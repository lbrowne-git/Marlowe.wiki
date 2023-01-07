# CSharpAnalyser

Namespace: Marlowe.CSharp

The CSharp implementation of the [Analyser](./marlowe.utilities.analyser.md), which acts as a
 contoller for the [CSharpLexer](./csharplexer.md) and [CSharpParser](./csharpparser.md) passing it an input stream.

```csharp
public class CSharpAnalyser : Marlowe.Utilities.Analyser
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Analyser](./marlowe.utilities.analyser.md) → [CSharpAnalyser](./marlowe.csharp.csharpanalyser.md)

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

## Constructors

### **CSharpAnalyser(String)**

```csharp
public CSharpAnalyser(string text)
```

#### Parameters

`text` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
