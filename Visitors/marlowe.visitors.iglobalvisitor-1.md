# IGlobalVisitor&lt;Result&gt;

Namespace: Marlowe.Visitors

```csharp
public interface IGlobalVisitor<Result>
```

#### Type Parameters

`Result`<br>

## Methods

### **HandleFunctionCall(Result)**

```csharp
Result HandleFunctionCall(Result methodCall)
```

#### Parameters

`methodCall` Result<br>

#### Returns

Result<br>

### **VisitBlock(BlockContext)**

```csharp
Result VisitBlock(BlockContext context)
```

#### Parameters

`context` [BlockContext](./csharpparser.blockcontext.md)<br>

#### Returns

Result<br>

### **VisitDeclarationStatement(DeclarationStatementContext)**

```csharp
Result VisitDeclarationStatement(DeclarationStatementContext context)
```

#### Parameters

`context` [DeclarationStatementContext](./csharpparser.declarationstatementcontext.md)<br>

#### Returns

Result<br>

### **VisitExpression(ExpressionContext)**

```csharp
Result VisitExpression(ExpressionContext context)
```

#### Parameters

`context` [ExpressionContext](./csharpparser.expressioncontext.md)<br>

#### Returns

Result<br>

### **VisitNamespace_or_type_name(Namespace_or_type_nameContext)**

```csharp
Result VisitNamespace_or_type_name(Namespace_or_type_nameContext context)
```

#### Parameters

`context` [Namespace_or_type_nameContext](./csharpparser.namespace_or_type_namecontext.md)<br>

#### Returns

Result<br>

### **VisitPrimary_expression_start(Primary_expression_startContext)**

```csharp
Result VisitPrimary_expression_start(Primary_expression_startContext context)
```

#### Parameters

`context` [Primary_expression_startContext](./csharpparser.primary_expression_startcontext.md)<br>

#### Returns

Result<br>

### **VisitIdentifier(IdentifierContext)**

```csharp
object VisitIdentifier(IdentifierContext context)
```

#### Parameters

`context` [IdentifierContext](./csharpparser.identifiercontext.md)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
