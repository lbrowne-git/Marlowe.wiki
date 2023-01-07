# ITypeVisitor&lt;Result&gt;

Namespace: Marlowe.Visitors

```csharp
public interface ITypeVisitor<Result> : IGlobalVisitor`1
```

#### Type Parameters

`Result`<br>

Implements IGlobalVisitor&lt;Result&gt;

## Methods

### **VisitBase_type(Base_typeContext)**

```csharp
Result VisitBase_type(Base_typeContext context)
```

#### Parameters

`context` [Base_typeContext](./csharpparser.base_typecontext.md)<br>

#### Returns

Result<br>

### **VisitClass_type(Class_typeContext)**

```csharp
Result VisitClass_type(Class_typeContext context)
```

#### Parameters

`context` [Class_typeContext](./csharpparser.class_typecontext.md)<br>

#### Returns

Result<br>

### **VisitFloating_point_type(Floating_point_typeContext)**

```csharp
Result VisitFloating_point_type(Floating_point_typeContext context)
```

#### Parameters

`context` [Floating_point_typeContext](./csharpparser.floating_point_typecontext.md)<br>

#### Returns

Result<br>

### **VisitIntegral_type(Integral_typeContext)**

```csharp
Result VisitIntegral_type(Integral_typeContext context)
```

#### Parameters

`context` [Integral_typeContext](./csharpparser.integral_typecontext.md)<br>

#### Returns

Result<br>

### **VisitLiteralExpression(LiteralExpressionContext)**

```csharp
Result VisitLiteralExpression(LiteralExpressionContext context)
```

#### Parameters

`context` [LiteralExpressionContext](./csharpparser.literalexpressioncontext.md)<br>

#### Returns

Result<br>

### **VisitNumeric_type(Numeric_typeContext)**

```csharp
Result VisitNumeric_type(Numeric_typeContext context)
```

#### Parameters

`context` [Numeric_typeContext](./csharpparser.numeric_typecontext.md)<br>

#### Returns

Result<br>

### **VisitSimple_type(Simple_typeContext)**

```csharp
Result VisitSimple_type(Simple_typeContext context)
```

#### Parameters

`context` [Simple_typeContext](./csharpparser.simple_typecontext.md)<br>

#### Returns

Result<br>

### **VisitType_(Type_Context)**

```csharp
Result VisitType_(Type_Context context)
```

#### Parameters

`context` [Type_Context](./csharpparser.type_context.md)<br>

#### Returns

Result<br>

### **VisitType_declaration(Type_declarationContext)**

```csharp
Result VisitType_declaration(Type_declarationContext context)
```

#### Parameters

`context` [Type_declarationContext](./csharpparser.type_declarationcontext.md)<br>

#### Returns

Result<br>
