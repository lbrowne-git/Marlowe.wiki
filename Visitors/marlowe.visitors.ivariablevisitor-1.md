# IVariableVisitor&lt;Result&gt;

Namespace: Marlowe.Visitors

```csharp
public interface IVariableVisitor<Result> : IGlobalVisitor`1
```

#### Type Parameters

`Result`<br>

Implements IGlobalVisitor&lt;Result&gt;

## Methods

### **VisitBoolean_literal(Boolean_literalContext)**

```csharp
Result VisitBoolean_literal(Boolean_literalContext context)
```

#### Parameters

`context` [Boolean_literalContext](./csharpparser.boolean_literalcontext.md)<br>

#### Returns

Result<br>

### **VisitField_declaration(Field_declarationContext)**

```csharp
Result VisitField_declaration(Field_declarationContext context)
```

#### Parameters

`context` [Field_declarationContext](./csharpparser.field_declarationcontext.md)<br>

#### Returns

Result<br>

### **VisitLiteral(LiteralContext)**

```csharp
Result VisitLiteral(LiteralContext context)
```

#### Parameters

`context` [LiteralContext](./csharpparser.literalcontext.md)<br>

#### Returns

Result<br>

### **VisitLocal_variable_declaration(Local_variable_declarationContext)**

```csharp
Result VisitLocal_variable_declaration(Local_variable_declarationContext context)
```

#### Parameters

`context` [Local_variable_declarationContext](./csharpparser.local_variable_declarationcontext.md)<br>

#### Returns

Result<br>

### **VisitLocal_variable_declarator(Local_variable_declaratorContext)**

```csharp
Result VisitLocal_variable_declarator(Local_variable_declaratorContext context)
```

#### Parameters

`context` [Local_variable_declaratorContext](./csharpparser.local_variable_declaratorcontext.md)<br>

#### Returns

Result<br>

### **VisitLocal_variable_initializer(Local_variable_initializerContext)**

```csharp
Result VisitLocal_variable_initializer(Local_variable_initializerContext context)
```

#### Parameters

`context` [Local_variable_initializerContext](./csharpparser.local_variable_initializercontext.md)<br>

#### Returns

Result<br>

### **VisitLocal_variable_type(Local_variable_typeContext)**

```csharp
Result VisitLocal_variable_type(Local_variable_typeContext context)
```

#### Parameters

`context` [Local_variable_typeContext](./csharpparser.local_variable_typecontext.md)<br>

#### Returns

Result<br>

### **VisitParenthesisExpressions(ParenthesisExpressionsContext)**

```csharp
Result VisitParenthesisExpressions(ParenthesisExpressionsContext context)
```

#### Parameters

`context` [ParenthesisExpressionsContext](./csharpparser.parenthesisexpressionscontext.md)<br>

#### Returns

Result<br>

### **VisitSwitch_expression(Switch_expressionContext)**

```csharp
Result VisitSwitch_expression(Switch_expressionContext context)
```

#### Parameters

`context` [Switch_expressionContext](./csharpparser.switch_expressioncontext.md)<br>

#### Returns

Result<br>

### **VisitTyped_member_declaration(Typed_member_declarationContext)**

```csharp
Result VisitTyped_member_declaration(Typed_member_declarationContext context)
```

#### Parameters

`context` [Typed_member_declarationContext](./csharpparser.typed_member_declarationcontext.md)<br>

#### Returns

Result<br>

### **VisitVariable_declarator(Variable_declaratorContext)**

```csharp
Result VisitVariable_declarator(Variable_declaratorContext context)
```

#### Parameters

`context` [Variable_declaratorContext](./csharpparser.variable_declaratorcontext.md)<br>

#### Returns

Result<br>

### **VisitVariable_declarators(Variable_declaratorsContext)**

```csharp
Result VisitVariable_declarators(Variable_declaratorsContext context)
```

#### Parameters

`context` [Variable_declaratorsContext](./csharpparser.variable_declaratorscontext.md)<br>

#### Returns

Result<br>

### **VisitVariable_initializer(Variable_initializerContext)**

```csharp
Result VisitVariable_initializer(Variable_initializerContext context)
```

#### Parameters

`context` [Variable_initializerContext](./csharpparser.variable_initializercontext.md)<br>

#### Returns

Result<br>
