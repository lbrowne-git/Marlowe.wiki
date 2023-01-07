[`< Back`](./)

---

# CSharpVisitor

Namespace: Marlowe.CSharp

The CSharpVisitor provides a way of accessing the data analysed by the CSharpParser. 
 This is done by analysing the context generated from thhe parser to perform sythnaxical
 analysis on these contexts.This allows for the creation of a symbol tree from the source code.

```csharp
public class CSharpVisitor : Marlowe.Utilities.SymbolTable, Marlowe.Visitors.ICSharpVisitor`1[[Marlowe.Utilities.SymbolNode, Marlowe, Version=0.8.0.0, Culture=neutral, PublicKeyToken=null]], Marlowe.Visitors.ILogicalOperationsVisitor`1[[Marlowe.Utilities.SymbolNode, Marlowe, Version=0.8.0.0, Culture=neutral, PublicKeyToken=null]], Marlowe.Visitors.IGlobalVisitor`1[[Marlowe.Utilities.SymbolNode, Marlowe, Version=0.8.0.0, Culture=neutral, PublicKeyToken=null]], Marlowe.Visitors.ITypeVisitor`1[[Marlowe.Utilities.SymbolNode, Marlowe, Version=0.8.0.0, Culture=neutral, PublicKeyToken=null]], Marlowe.Visitors.IVariableVisitor`1[[Marlowe.Utilities.SymbolNode, Marlowe, Version=0.8.0.0, Culture=neutral, PublicKeyToken=null]], Marlowe.Visitors.IAssignmentVisitor`1[[Marlowe.Utilities.SymbolNode, Marlowe, Version=0.8.0.0, Culture=neutral, PublicKeyToken=null]], Marlowe.Visitors.IAccessVisitor`1[[Marlowe.Utilities.SymbolNode, Marlowe, Version=0.8.0.0, Culture=neutral, PublicKeyToken=null]], Marlowe.Visitors.INamespaceVisitor`1[[Marlowe.Utilities.SymbolNode, Marlowe, Version=0.8.0.0, Culture=neutral, PublicKeyToken=null]], Marlowe.Visitors.IClassVisitor`1[[Marlowe.Utilities.SymbolNode, Marlowe, Version=0.8.0.0, Culture=neutral, PublicKeyToken=null]], Marlowe.Visitors.IMethodVisitor`1[[Marlowe.Utilities.SymbolNode, Marlowe, Version=0.8.0.0, Culture=neutral, PublicKeyToken=null]], Antlr4.Runtime.Tree.IParseTreeVisitor`1[[Marlowe.Utilities.SymbolNode, Marlowe, Version=0.8.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [SymbolTable](./marlowe.utilities.symboltable) → [CSharpVisitor](./marlowe.csharp.csharpvisitor)<br>
Implements [ICSharpVisitor&lt;SymbolNode&gt;](./marlowe.visitors.icsharpvisitor-1), [ILogicalOperationsVisitor&lt;SymbolNode&gt;](./marlowe.visitors.ilogicaloperationsvisitor-1), [IGlobalVisitor&lt;SymbolNode&gt;](./marlowe.visitors.iglobalvisitor-1), [ITypeVisitor&lt;SymbolNode&gt;](./marlowe.visitors.itypevisitor-1), [IVariableVisitor&lt;SymbolNode&gt;](./marlowe.visitors.ivariablevisitor-1), [IAssignmentVisitor&lt;SymbolNode&gt;](./marlowe.visitors.iassignmentvisitor-1), [IAccessVisitor&lt;SymbolNode&gt;](./marlowe.visitors.iaccessvisitor-1), [INamespaceVisitor&lt;SymbolNode&gt;](./marlowe.visitors.inamespacevisitor-1), [IClassVisitor&lt;SymbolNode&gt;](./marlowe.visitors.iclassvisitor-1), [IMethodVisitor&lt;SymbolNode&gt;](./marlowe.visitors.imethodvisitor-1), IParseTreeVisitor&lt;SymbolNode&gt;

## Fields

### **ClassName**

```csharp
public string ClassName;
```

### **Namespace**

```csharp
public string Namespace;
```

### **criteria**

```csharp
public EntryPointCriteria criteria;
```

### **Variables**

```csharp
public Dictionary<string, SymbolNode> Variables;
```

### **Functions**

```csharp
public Dictionary<string, SymbolFunctionNode> Functions;
```

### **Directives**

```csharp
public Dictionary<string, SymbolNode> Directives;
```

## Properties

### **OverFlowCounter**

```csharp
public int OverFlowCounter { get; private set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Constructors

### **CSharpVisitor(Levels)**

```csharp
public CSharpVisitor(Levels level)
```

#### Parameters

`level` [Levels](./marlowe.logger.ilogger.levels)<br>

### **CSharpVisitor()**

```csharp
public CSharpVisitor()
```

## Methods

### **VisitIdentifier(IdentifierContext)**

```csharp
public object VisitIdentifier(IdentifierContext context)
```

#### Parameters

`context` [IdentifierContext](./csharpparser.identifiercontext)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **VisitCompilation_unit(Compilation_unitContext)**

```csharp
public SymbolNode VisitCompilation_unit(Compilation_unitContext context)
```

#### Parameters

`context` [Compilation_unitContext](./csharpparser.compilation_unitcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitNamespace_member_declarations(Namespace_member_declarationsContext)**

```csharp
public SymbolNode VisitNamespace_member_declarations(Namespace_member_declarationsContext context)
```

#### Parameters

`context` [Namespace_member_declarationsContext](./csharpparser.namespace_member_declarationscontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitNamespace_member_declaration(Namespace_member_declarationContext)**

```csharp
public SymbolNode VisitNamespace_member_declaration(Namespace_member_declarationContext context)
```

#### Parameters

`context` [Namespace_member_declarationContext](./csharpparser.namespace_member_declarationcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitNamespace_declaration(Namespace_declarationContext)**

```csharp
public SymbolNode VisitNamespace_declaration(Namespace_declarationContext context)
```

#### Parameters

`context` [Namespace_declarationContext](./csharpparser.namespace_declarationcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitQualified_identifier(Qualified_identifierContext)**

```csharp
public SymbolNode VisitQualified_identifier(Qualified_identifierContext context)
```

#### Parameters

`context` [Qualified_identifierContext](./csharpparser.qualified_identifiercontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitNamespace_body(Namespace_bodyContext)**

```csharp
public SymbolNode VisitNamespace_body(Namespace_bodyContext context)
```

#### Parameters

`context` [Namespace_bodyContext](./csharpparser.namespace_bodycontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitClass_definition(Class_definitionContext)**

```csharp
public SymbolNode VisitClass_definition(Class_definitionContext context)
```

#### Parameters

`context` [Class_definitionContext](./csharpparser.class_definitioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitClass_body(Class_bodyContext)**

```csharp
public SymbolNode VisitClass_body(Class_bodyContext context)
```

#### Parameters

`context` [Class_bodyContext](./csharpparser.class_bodycontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitClass_member_declarations(Class_member_declarationsContext)**

```csharp
public SymbolNode VisitClass_member_declarations(Class_member_declarationsContext context)
```

#### Parameters

`context` [Class_member_declarationsContext](./csharpparser.class_member_declarationscontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitClass_member_declaration(Class_member_declarationContext)**

```csharp
public SymbolNode VisitClass_member_declaration(Class_member_declarationContext context)
```

#### Parameters

`context` [Class_member_declarationContext](./csharpparser.class_member_declarationcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitCommon_member_declaration(Common_member_declarationContext)**

```csharp
public SymbolNode VisitCommon_member_declaration(Common_member_declarationContext context)
```

#### Parameters

`context` [Common_member_declarationContext](./csharpparser.common_member_declarationcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitTyped_member_declaration(Typed_member_declarationContext)**

```csharp
public SymbolNode VisitTyped_member_declaration(Typed_member_declarationContext context)
```

#### Parameters

`context` [Typed_member_declarationContext](./csharpparser.typed_member_declarationcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitField_declaration(Field_declarationContext)**

```csharp
public SymbolNode VisitField_declaration(Field_declarationContext context)
```

#### Parameters

`context` [Field_declarationContext](./csharpparser.field_declarationcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitVariable_declarators(Variable_declaratorsContext)**

```csharp
public SymbolNode VisitVariable_declarators(Variable_declaratorsContext context)
```

#### Parameters

`context` [Variable_declaratorsContext](./csharpparser.variable_declaratorscontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitVariable_declarator(Variable_declaratorContext)**

```csharp
public SymbolNode VisitVariable_declarator(Variable_declaratorContext context)
```

#### Parameters

`context` [Variable_declaratorContext](./csharpparser.variable_declaratorcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitVariable_initializer(Variable_initializerContext)**

```csharp
public SymbolNode VisitVariable_initializer(Variable_initializerContext context)
```

#### Parameters

`context` [Variable_initializerContext](./csharpparser.variable_initializercontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitMethod_declaration(Method_declarationContext)**

```csharp
public SymbolNode VisitMethod_declaration(Method_declarationContext context)
```

#### Parameters

`context` [Method_declarationContext](./csharpparser.method_declarationcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitFormal_parameter_list(Formal_parameter_listContext)**

```csharp
public SymbolNode VisitFormal_parameter_list(Formal_parameter_listContext context)
```

#### Parameters

`context` [Formal_parameter_listContext](./csharpparser.formal_parameter_listcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitFixed_parameters(Fixed_parametersContext)**

```csharp
public SymbolNode VisitFixed_parameters(Fixed_parametersContext context)
```

#### Parameters

`context` [Fixed_parametersContext](./csharpparser.fixed_parameterscontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitFixed_parameter(Fixed_parameterContext)**

```csharp
public SymbolNode VisitFixed_parameter(Fixed_parameterContext context)
```

#### Parameters

`context` [Fixed_parameterContext](./csharpparser.fixed_parametercontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitArg_declaration(Arg_declarationContext)**

```csharp
public SymbolNode VisitArg_declaration(Arg_declarationContext context)
```

#### Parameters

`context` [Arg_declarationContext](./csharpparser.arg_declarationcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitMethod_body(Method_bodyContext)**

```csharp
public SymbolNode VisitMethod_body(Method_bodyContext context)
```

#### Parameters

`context` [Method_bodyContext](./csharpparser.method_bodycontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitBlock(BlockContext)**

```csharp
public SymbolNode VisitBlock(BlockContext context)
```

#### Parameters

`context` [BlockContext](./csharpparser.blockcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitStatement_list(Statement_listContext)**

```csharp
public SymbolNode VisitStatement_list(Statement_listContext context)
```

#### Parameters

`context` [Statement_listContext](./csharpparser.statement_listcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitStatement(StatementContext)**

```csharp
public SymbolNode VisitStatement(StatementContext context)
```

#### Parameters

`context` [StatementContext](./csharpparser.statementcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitEmbedded_statement(Embedded_statementContext)**

```csharp
public SymbolNode VisitEmbedded_statement(Embedded_statementContext context)
```

#### Parameters

`context` [Embedded_statementContext](./csharpparser.embedded_statementcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitSimple_embedded_statement(Simple_embedded_statementContext)**

```csharp
public SymbolNode VisitSimple_embedded_statement(Simple_embedded_statementContext context)
```

#### Parameters

`context` [Simple_embedded_statementContext](./csharpparser.simple_embedded_statementcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitWhileStatement(WhileStatementContext)**

```csharp
public SymbolNode VisitWhileStatement(WhileStatementContext context)
```

#### Parameters

`context` [WhileStatementContext](./csharpparser.whilestatementcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitExpressionStatement(ExpressionStatementContext)**

```csharp
public SymbolNode VisitExpressionStatement(ExpressionStatementContext context)
```

#### Parameters

`context` [ExpressionStatementContext](./csharpparser.expressionstatementcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitReturnStatement(ReturnStatementContext)**

```csharp
public SymbolNode VisitReturnStatement(ReturnStatementContext context)
```

#### Parameters

`context` [ReturnStatementContext](./csharpparser.returnstatementcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitIfStatement(IfStatementContext)**

```csharp
public SymbolNode VisitIfStatement(IfStatementContext context)
```

#### Parameters

`context` [IfStatementContext](./csharpparser.ifstatementcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitIf_body(If_bodyContext)**

```csharp
public SymbolNode VisitIf_body(If_bodyContext context)
```

#### Parameters

`context` [If_bodyContext](./csharpparser.if_bodycontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitLabeled_Statement(Labeled_StatementContext)**

```csharp
public SymbolNode VisitLabeled_Statement(Labeled_StatementContext context)
```

#### Parameters

`context` [Labeled_StatementContext](./csharpparser.labeled_statementcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitMethod_member_name(Method_member_nameContext)**

```csharp
public SymbolNode VisitMethod_member_name(Method_member_nameContext context)
```

#### Parameters

`context` [Method_member_nameContext](./csharpparser.method_member_namecontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitDeclarationStatement(DeclarationStatementContext)**

```csharp
public SymbolNode VisitDeclarationStatement(DeclarationStatementContext context)
```

#### Parameters

`context` [DeclarationStatementContext](./csharpparser.declarationstatementcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitLocal_variable_declaration(Local_variable_declarationContext)**

```csharp
public SymbolNode VisitLocal_variable_declaration(Local_variable_declarationContext context)
```

#### Parameters

`context` [Local_variable_declarationContext](./csharpparser.local_variable_declarationcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitLocal_variable_type(Local_variable_typeContext)**

```csharp
public SymbolNode VisitLocal_variable_type(Local_variable_typeContext context)
```

#### Parameters

`context` [Local_variable_typeContext](./csharpparser.local_variable_typecontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitLocal_variable_declarator(Local_variable_declaratorContext)**

```csharp
public SymbolNode VisitLocal_variable_declarator(Local_variable_declaratorContext context)
```

#### Parameters

`context` [Local_variable_declaratorContext](./csharpparser.local_variable_declaratorcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitLocal_variable_initializer(Local_variable_initializerContext)**

```csharp
public SymbolNode VisitLocal_variable_initializer(Local_variable_initializerContext context)
```

#### Parameters

`context` [Local_variable_initializerContext](./csharpparser.local_variable_initializercontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitExpression(ExpressionContext)**

```csharp
public SymbolNode VisitExpression(ExpressionContext context)
```

#### Parameters

`context` [ExpressionContext](./csharpparser.expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **HandleFunctionCall(SymbolNode)**

```csharp
public SymbolNode HandleFunctionCall(SymbolNode methodCall)
```

#### Parameters

`methodCall` [SymbolNode](./marlowe.utilities.symbolnode)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitNon_assignment_expression(Non_assignment_expressionContext)**

```csharp
public SymbolNode VisitNon_assignment_expression(Non_assignment_expressionContext context)
```

#### Parameters

`context` [Non_assignment_expressionContext](./csharpparser.non_assignment_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitConditional_expression(Conditional_expressionContext)**

```csharp
public SymbolNode VisitConditional_expression(Conditional_expressionContext context)
```

#### Parameters

`context` [Conditional_expressionContext](./csharpparser.conditional_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitNull_coalescing_expression(Null_coalescing_expressionContext)**

```csharp
public SymbolNode VisitNull_coalescing_expression(Null_coalescing_expressionContext context)
```

#### Parameters

`context` [Null_coalescing_expressionContext](./csharpparser.null_coalescing_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitConditional_or_expression(Conditional_or_expressionContext)**

```csharp
public SymbolNode VisitConditional_or_expression(Conditional_or_expressionContext context)
```

#### Parameters

`context` [Conditional_or_expressionContext](./csharpparser.conditional_or_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitConditional_and_expression(Conditional_and_expressionContext)**

```csharp
public SymbolNode VisitConditional_and_expression(Conditional_and_expressionContext context)
```

#### Parameters

`context` [Conditional_and_expressionContext](./csharpparser.conditional_and_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitInclusive_or_expression(Inclusive_or_expressionContext)**

```csharp
public SymbolNode VisitInclusive_or_expression(Inclusive_or_expressionContext context)
```

#### Parameters

`context` [Inclusive_or_expressionContext](./csharpparser.inclusive_or_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitExclusive_or_expression(Exclusive_or_expressionContext)**

```csharp
public SymbolNode VisitExclusive_or_expression(Exclusive_or_expressionContext context)
```

#### Parameters

`context` [Exclusive_or_expressionContext](./csharpparser.exclusive_or_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitAnd_expression(And_expressionContext)**

```csharp
public SymbolNode VisitAnd_expression(And_expressionContext context)
```

#### Parameters

`context` [And_expressionContext](./csharpparser.and_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitEquality_expression(Equality_expressionContext)**

```csharp
public SymbolNode VisitEquality_expression(Equality_expressionContext context)
```

#### Parameters

`context` [Equality_expressionContext](./csharpparser.equality_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitRelational_expression(Relational_expressionContext)**

```csharp
public SymbolNode VisitRelational_expression(Relational_expressionContext context)
```

#### Parameters

`context` [Relational_expressionContext](./csharpparser.relational_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitShift_expression(Shift_expressionContext)**

```csharp
public SymbolNode VisitShift_expression(Shift_expressionContext context)
```

#### Parameters

`context` [Shift_expressionContext](./csharpparser.shift_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitAdditive_expression(Additive_expressionContext)**

```csharp
public SymbolNode VisitAdditive_expression(Additive_expressionContext context)
```

#### Parameters

`context` [Additive_expressionContext](./csharpparser.additive_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitMultiplicative_expression(Multiplicative_expressionContext)**

```csharp
public SymbolNode VisitMultiplicative_expression(Multiplicative_expressionContext context)
```

#### Parameters

`context` [Multiplicative_expressionContext](./csharpparser.multiplicative_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitSwitch_expression(Switch_expressionContext)**

```csharp
public SymbolNode VisitSwitch_expression(Switch_expressionContext context)
```

#### Parameters

`context` [Switch_expressionContext](./csharpparser.switch_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitRange_expression(Range_expressionContext)**

```csharp
public SymbolNode VisitRange_expression(Range_expressionContext context)
```

#### Parameters

`context` [Range_expressionContext](./csharpparser.range_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitAssignment(AssignmentContext)**

```csharp
public SymbolNode VisitAssignment(AssignmentContext context)
```

#### Parameters

`context` [AssignmentContext](./csharpparser.assignmentcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitUnary_expression(Unary_expressionContext)**

```csharp
public SymbolNode VisitUnary_expression(Unary_expressionContext context)
```

#### Parameters

`context` [Unary_expressionContext](./csharpparser.unary_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitPrimary_expression(Primary_expressionContext)**

```csharp
public SymbolNode VisitPrimary_expression(Primary_expressionContext context)
```

#### Parameters

`context` [Primary_expressionContext](./csharpparser.primary_expressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitMethod_invocation(Method_invocationContext)**

```csharp
public SymbolNode VisitMethod_invocation(Method_invocationContext context)
```

#### Parameters

`context` [Method_invocationContext](./csharpparser.method_invocationcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitArgument_list(Argument_listContext)**

```csharp
public SymbolNode VisitArgument_list(Argument_listContext context)
```

#### Parameters

`context` [Argument_listContext](./csharpparser.argument_listcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitArgument(ArgumentContext)**

```csharp
public SymbolNode VisitArgument(ArgumentContext context)
```

#### Parameters

`context` [ArgumentContext](./csharpparser.argumentcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitPrimary_expression_start(Primary_expression_startContext)**

```csharp
public SymbolNode VisitPrimary_expression_start(Primary_expression_startContext context)
```

#### Parameters

`context` [Primary_expression_startContext](./csharpparser.primary_expression_startcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitParenthesisExpressions(ParenthesisExpressionsContext)**

```csharp
public SymbolNode VisitParenthesisExpressions(ParenthesisExpressionsContext context)
```

#### Parameters

`context` [ParenthesisExpressionsContext](./csharpparser.parenthesisexpressionscontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitSimpleNameExpression(SimpleNameExpressionContext)**

```csharp
public SymbolNode VisitSimpleNameExpression(SimpleNameExpressionContext context)
```

#### Parameters

`context` [SimpleNameExpressionContext](./csharpparser.simplenameexpressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitType_(Type_Context)**

```csharp
public SymbolNode VisitType_(Type_Context context)
```

#### Parameters

`context` [Type_Context](./csharpparser.type_context)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitBase_type(Base_typeContext)**

```csharp
public SymbolNode VisitBase_type(Base_typeContext context)
```

#### Parameters

`context` [Base_typeContext](./csharpparser.base_typecontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitClass_type(Class_typeContext)**

```csharp
public SymbolNode VisitClass_type(Class_typeContext context)
```

#### Parameters

`context` [Class_typeContext](./csharpparser.class_typecontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitSimple_type(Simple_typeContext)**

```csharp
public SymbolNode VisitSimple_type(Simple_typeContext context)
```

#### Parameters

`context` [Simple_typeContext](./csharpparser.simple_typecontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitNumeric_type(Numeric_typeContext)**

```csharp
public SymbolNode VisitNumeric_type(Numeric_typeContext context)
```

#### Parameters

`context` [Numeric_typeContext](./csharpparser.numeric_typecontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitIntegral_type(Integral_typeContext)**

```csharp
public SymbolNode VisitIntegral_type(Integral_typeContext context)
```

#### Parameters

`context` [Integral_typeContext](./csharpparser.integral_typecontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitFloating_point_type(Floating_point_typeContext)**

```csharp
public SymbolNode VisitFloating_point_type(Floating_point_typeContext context)
```

#### Parameters

`context` [Floating_point_typeContext](./csharpparser.floating_point_typecontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitLiteralExpression(LiteralExpressionContext)**

```csharp
public SymbolNode VisitLiteralExpression(LiteralExpressionContext context)
```

#### Parameters

`context` [LiteralExpressionContext](./csharpparser.literalexpressioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitLiteral(LiteralContext)**

```csharp
public SymbolNode VisitLiteral(LiteralContext context)
```

#### Parameters

`context` [LiteralContext](./csharpparser.literalcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitBoolean_literal(Boolean_literalContext)**

```csharp
public SymbolNode VisitBoolean_literal(Boolean_literalContext context)
```

#### Parameters

`context` [Boolean_literalContext](./csharpparser.boolean_literalcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitString_literal(String_literalContext)**

```csharp
public SymbolNode VisitString_literal(String_literalContext context)
```

#### Parameters

`context` [String_literalContext](./csharpparser.string_literalcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitType_declaration(Type_declarationContext)**

```csharp
public SymbolNode VisitType_declaration(Type_declarationContext context)
```

#### Parameters

`context` [Type_declarationContext](./csharpparser.type_declarationcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitAttributes(AttributesContext)**

```csharp
public SymbolNode VisitAttributes(AttributesContext context)
```

#### Parameters

`context` [AttributesContext](./csharpparser.attributescontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitAttribute_section(Attribute_sectionContext)**

```csharp
public SymbolNode VisitAttribute_section(Attribute_sectionContext context)
```

#### Parameters

`context` [Attribute_sectionContext](./csharpparser.attribute_sectioncontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitAttribute_target(Attribute_targetContext)**

```csharp
public SymbolNode VisitAttribute_target(Attribute_targetContext context)
```

#### Parameters

`context` [Attribute_targetContext](./csharpparser.attribute_targetcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitKeyword(KeywordContext)**

```csharp
public SymbolNode VisitKeyword(KeywordContext context)
```

#### Parameters

`context` [KeywordContext](./csharpparser.keywordcontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitAll_member_modifiers(All_member_modifiersContext)**

```csharp
public SymbolNode VisitAll_member_modifiers(All_member_modifiersContext context)
```

#### Parameters

`context` [All_member_modifiersContext](./csharpparser.all_member_modifierscontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitAll_member_modifier(All_member_modifierContext)**

```csharp
public SymbolNode VisitAll_member_modifier(All_member_modifierContext context)
```

#### Parameters

`context` [All_member_modifierContext](./csharpparser.all_member_modifiercontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitUsing_directives(Using_directivesContext)**

```csharp
public SymbolNode VisitUsing_directives(Using_directivesContext context)
```

#### Parameters

`context` [Using_directivesContext](./csharpparser.using_directivescontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitUsingNamespaceDirective(UsingNamespaceDirectiveContext)**

```csharp
public SymbolNode VisitUsingNamespaceDirective(UsingNamespaceDirectiveContext context)
```

#### Parameters

`context` [UsingNamespaceDirectiveContext](./csharpparser.usingnamespacedirectivecontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitNamespace_or_type_name(Namespace_or_type_nameContext)**

```csharp
public SymbolNode VisitNamespace_or_type_name(Namespace_or_type_nameContext context)
```

#### Parameters

`context` [Namespace_or_type_nameContext](./csharpparser.namespace_or_type_namecontext)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **Visit(IParseTree)**

```csharp
public SymbolNode Visit(IParseTree tree)
```

#### Parameters

`tree` IParseTree<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitChildren(IRuleNode)**

```csharp
public SymbolNode VisitChildren(IRuleNode node)
```

#### Parameters

`node` IRuleNode<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitTerminal(ITerminalNode)**

```csharp
public SymbolNode VisitTerminal(ITerminalNode node)
```

#### Parameters

`node` ITerminalNode<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **VisitErrorNode(IErrorNode)**

```csharp
public SymbolNode VisitErrorNode(IErrorNode node)
```

#### Parameters

`node` IErrorNode<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **AggregateSymbolNode(SymbolNode, SymbolNode)**

```csharp
protected internal SymbolNode AggregateSymbolNode(SymbolNode aggregate, SymbolNode nextSymbolNode)
```

#### Parameters

`aggregate` [SymbolNode](./marlowe.utilities.symbolnode)<br>

`nextSymbolNode` [SymbolNode](./marlowe.utilities.symbolnode)<br>

#### Returns

[SymbolNode](./marlowe.utilities.symbolnode)<br>

### **ShouldVisitNextChild(IRuleNode, SymbolNode)**

```csharp
protected internal bool ShouldVisitNextChild(IRuleNode node, SymbolNode currentSymbolNode)
```

#### Parameters

`node` IRuleNode<br>

`currentSymbolNode` [SymbolNode](./marlowe.utilities.symbolnode)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

---

[`< Back`](./)
