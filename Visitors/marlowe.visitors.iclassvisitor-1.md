# IClassVisitor&lt;Result&gt;

Namespace: Marlowe.Visitors

```csharp
public interface IClassVisitor<Result> : IGlobalVisitor`1
```

#### Type Parameters

`Result`<br>

Implements IGlobalVisitor&lt;Result&gt;

## Methods

### **VisitClass_definition(Class_definitionContext)**

```csharp
Result VisitClass_definition(Class_definitionContext context)
```

#### Parameters

`context` [Class_definitionContext](./csharpparser.class_definitioncontext.md)<br>

#### Returns

Result<br>

### **VisitClass_body(Class_bodyContext)**

```csharp
Result VisitClass_body(Class_bodyContext context)
```

#### Parameters

`context` [Class_bodyContext](./csharpparser.class_bodycontext.md)<br>

#### Returns

Result<br>

### **VisitClass_member_declarations(Class_member_declarationsContext)**

```csharp
Result VisitClass_member_declarations(Class_member_declarationsContext context)
```

#### Parameters

`context` [Class_member_declarationsContext](./csharpparser.class_member_declarationscontext.md)<br>

#### Returns

Result<br>

### **VisitClass_member_declaration(Class_member_declarationContext)**

```csharp
Result VisitClass_member_declaration(Class_member_declarationContext context)
```

#### Parameters

`context` [Class_member_declarationContext](./csharpparser.class_member_declarationcontext.md)<br>

#### Returns

Result<br>

### **VisitCommon_member_declaration(Common_member_declarationContext)**

```csharp
Result VisitCommon_member_declaration(Common_member_declarationContext context)
```

#### Parameters

`context` [Common_member_declarationContext](./csharpparser.common_member_declarationcontext.md)<br>

#### Returns

Result<br>
