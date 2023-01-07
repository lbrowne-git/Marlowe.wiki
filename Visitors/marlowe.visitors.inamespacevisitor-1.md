# INamespaceVisitor&lt;Result&gt;

Namespace: Marlowe.Visitors

Segregated functionality of [ICSharpParserVisitor&lt;Result&gt;](./icsharpparservisitor-1.md). Contains the abstract implementation of the Namespace contexts related to the [CSharpParser](./csharpparser.md)

```csharp
public interface INamespaceVisitor<Result> : IGlobalVisitor`1
```

#### Type Parameters

`Result`<br>

Implements IGlobalVisitor&lt;Result&gt;

## Methods

### **VisitNamespace_or_type_name(Namespace_or_type_nameContext)**

```csharp
Result VisitNamespace_or_type_name(Namespace_or_type_nameContext context)
```

#### Parameters

`context` [Namespace_or_type_nameContext](./csharpparser.namespace_or_type_namecontext.md)<br>

#### Returns

Result<br>

### **VisitNamespace_member_declarations(Namespace_member_declarationsContext)**

```csharp
Result VisitNamespace_member_declarations(Namespace_member_declarationsContext context)
```

#### Parameters

`context` [Namespace_member_declarationsContext](./csharpparser.namespace_member_declarationscontext.md)<br>

#### Returns

Result<br>

### **VisitNamespace_member_declaration(Namespace_member_declarationContext)**

```csharp
Result VisitNamespace_member_declaration(Namespace_member_declarationContext context)
```

#### Parameters

`context` [Namespace_member_declarationContext](./csharpparser.namespace_member_declarationcontext.md)<br>

#### Returns

Result<br>

### **VisitNamespace_declaration(Namespace_declarationContext)**

```csharp
Result VisitNamespace_declaration(Namespace_declarationContext context)
```

#### Parameters

`context` [Namespace_declarationContext](./csharpparser.namespace_declarationcontext.md)<br>

#### Returns

Result<br>

### **VisitNamespace_body(Namespace_bodyContext)**

```csharp
Result VisitNamespace_body(Namespace_bodyContext context)
```

#### Parameters

`context` [Namespace_bodyContext](./csharpparser.namespace_bodycontext.md)<br>

#### Returns

Result<br>

### **VisitQualified_identifier(Qualified_identifierContext)**

```csharp
Result VisitQualified_identifier(Qualified_identifierContext context)
```

#### Parameters

`context` [Qualified_identifierContext](./csharpparser.qualified_identifiercontext.md)<br>

#### Returns

Result<br>

### **VisitUsing_directives(Using_directivesContext)**

```csharp
Result VisitUsing_directives(Using_directivesContext context)
```

#### Parameters

`context` [Using_directivesContext](./csharpparser.using_directivescontext.md)<br>

#### Returns

Result<br>

### **VisitUsingNamespaceDirective(UsingNamespaceDirectiveContext)**

```csharp
Result VisitUsingNamespaceDirective(UsingNamespaceDirectiveContext context)
```

#### Parameters

`context` [UsingNamespaceDirectiveContext](./csharpparser.usingnamespacedirectivecontext.md)<br>

#### Returns

Result<br>
