# IMethodVisitor&lt;Result&gt;

Namespace: Marlowe.Visitors

```csharp
public interface IMethodVisitor<Result> : IGlobalVisitor`1
```

#### Type Parameters

`Result`<br>

Implements IGlobalVisitor&lt;Result&gt;

## Methods

### **VisitArgument(ArgumentContext)**

```csharp
Result VisitArgument(ArgumentContext context)
```

#### Parameters

`context` [ArgumentContext](./csharpparser.argumentcontext.md)<br>

#### Returns

Result<br>

### **VisitArgument_list(Argument_listContext)**

```csharp
Result VisitArgument_list(Argument_listContext context)
```

#### Parameters

`context` [Argument_listContext](./csharpparser.argument_listcontext.md)<br>

#### Returns

Result<br>

### **VisitArg_declaration(Arg_declarationContext)**

```csharp
Result VisitArg_declaration(Arg_declarationContext context)
```

#### Parameters

`context` [Arg_declarationContext](./csharpparser.arg_declarationcontext.md)<br>

#### Returns

Result<br>

### **VisitExpressionStatement(ExpressionStatementContext)**

```csharp
Result VisitExpressionStatement(ExpressionStatementContext context)
```

#### Parameters

`context` [ExpressionStatementContext](./csharpparser.expressionstatementcontext.md)<br>

#### Returns

Result<br>

### **VisitFixed_parameter(Fixed_parameterContext)**

```csharp
Result VisitFixed_parameter(Fixed_parameterContext context)
```

#### Parameters

`context` [Fixed_parameterContext](./csharpparser.fixed_parametercontext.md)<br>

#### Returns

Result<br>

### **VisitFixed_parameters(Fixed_parametersContext)**

```csharp
Result VisitFixed_parameters(Fixed_parametersContext context)
```

#### Parameters

`context` [Fixed_parametersContext](./csharpparser.fixed_parameterscontext.md)<br>

#### Returns

Result<br>

### **VisitFormal_parameter_list(Formal_parameter_listContext)**

```csharp
Result VisitFormal_parameter_list(Formal_parameter_listContext context)
```

#### Parameters

`context` [Formal_parameter_listContext](./csharpparser.formal_parameter_listcontext.md)<br>

#### Returns

Result<br>

### **VisitLabeled_Statement(Labeled_StatementContext)**

```csharp
Result VisitLabeled_Statement(Labeled_StatementContext context)
```

#### Parameters

`context` [Labeled_StatementContext](./csharpparser.labeled_statementcontext.md)<br>

#### Returns

Result<br>

### **VisitMethod_body(Method_bodyContext)**

```csharp
Result VisitMethod_body(Method_bodyContext context)
```

#### Parameters

`context` [Method_bodyContext](./csharpparser.method_bodycontext.md)<br>

#### Returns

Result<br>

### **VisitMethod_declaration(Method_declarationContext)**

```csharp
Result VisitMethod_declaration(Method_declarationContext context)
```

#### Parameters

`context` [Method_declarationContext](./csharpparser.method_declarationcontext.md)<br>

#### Returns

Result<br>

### **VisitMethod_invocation(Method_invocationContext)**

```csharp
Result VisitMethod_invocation(Method_invocationContext context)
```

#### Parameters

`context` [Method_invocationContext](./csharpparser.method_invocationcontext.md)<br>

#### Returns

Result<br>

### **VisitMethod_member_name(Method_member_nameContext)**

```csharp
Result VisitMethod_member_name(Method_member_nameContext context)
```

#### Parameters

`context` [Method_member_nameContext](./csharpparser.method_member_namecontext.md)<br>

#### Returns

Result<br>

### **VisitReturnStatement(ReturnStatementContext)**

```csharp
Result VisitReturnStatement(ReturnStatementContext context)
```

#### Parameters

`context` [ReturnStatementContext](./csharpparser.returnstatementcontext.md)<br>

#### Returns

Result<br>

### **VisitSimple_embedded_statement(Simple_embedded_statementContext)**

```csharp
Result VisitSimple_embedded_statement(Simple_embedded_statementContext context)
```

#### Parameters

`context` [Simple_embedded_statementContext](./csharpparser.simple_embedded_statementcontext.md)<br>

#### Returns

Result<br>

### **VisitStatement(StatementContext)**

```csharp
Result VisitStatement(StatementContext context)
```

#### Parameters

`context` [StatementContext](./csharpparser.statementcontext.md)<br>

#### Returns

Result<br>

### **VisitStatement_list(Statement_listContext)**

```csharp
Result VisitStatement_list(Statement_listContext context)
```

#### Parameters

`context` [Statement_listContext](./csharpparser.statement_listcontext.md)<br>

#### Returns

Result<br>
