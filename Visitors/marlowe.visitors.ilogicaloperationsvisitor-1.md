# ILogicalOperationsVisitor&lt;Result&gt;

Namespace: Marlowe.Visitors

```csharp
public interface ILogicalOperationsVisitor<Result> : IGlobalVisitor`1
```

#### Type Parameters

`Result`<br>

Implements IGlobalVisitor&lt;Result&gt;

## Methods

### **VisitIfStatement(IfStatementContext)**

```csharp
Result VisitIfStatement(IfStatementContext context)
```

#### Parameters

`context` [IfStatementContext](./csharpparser.ifstatementcontext.md)<br>

#### Returns

Result<br>

### **VisitIf_body(If_bodyContext)**

```csharp
Result VisitIf_body(If_bodyContext context)
```

#### Parameters

`context` [If_bodyContext](./csharpparser.if_bodycontext.md)<br>

#### Returns

Result<br>

### **VisitWhileStatement(WhileStatementContext)**

```csharp
Result VisitWhileStatement(WhileStatementContext whileContext)
```

#### Parameters

`whileContext` [WhileStatementContext](./csharpparser.whilestatementcontext.md)<br>

#### Returns

Result<br>
