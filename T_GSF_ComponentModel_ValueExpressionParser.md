# ValueExpressionParser Class
 

Represents a parser for <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> instances.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;ExpressionCompiler<br />&nbsp;&nbsp;&nbsp;&nbsp;CompiledExpression(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ComponentModel_ValueExpressionParser_1">GSF.ComponentModel.ValueExpressionParser</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.ComponentModel.ValueExpressionParser<br />
**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ValueExpressionParser : <a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>>
```

**VB**<br />
``` VB
Public Class ValueExpressionParser
	Inherits <a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)
```

**C++**<br />
``` C++
public ref class ValueExpressionParser : public <a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>
```

**F#**<br />
``` F#
type ValueExpressionParser =  
    class
        inherit <a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.ValueExpressionParser = function();

Type.createClass(
	'GSF.ComponentModel.ValueExpressionParser',
	<a href="T_GSF_ComponentModel_ValueExpressionParser_1">GSF.ComponentModel.ValueExpressionParser`1</a>);
```

The ValueExpressionParser type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComponentModel_ValueExpressionParser__ctor_1">ValueExpressionParser(String)</a></td><td>
Creates a new ValueExpressionParser.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComponentModel_ValueExpressionParser__ctor">ValueExpressionParser(IValueExpressionAttribute, PropertyInfo)</a></td><td>
Creates a new ValueExpressionParser from the specified *valueExpressionAttribute* and *property* parameters deriving the base expression value from <a href="M_GSF_ComponentModel_IValueExpressionAttribute_GetPropertyUpdateValue">GetPropertyUpdateValue(PropertyInfo)</a>.</td></tr></table>&nbsp;
<a href="#valueexpressionparser-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_ComponentModel_ValueExpressionParser_DefaultTypeRegistry">DefaultTypeRegistry</a></td><td>
Gets the default TypeRegistry instance used for evaluating <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> instances.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>DynamicTypeLookup</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Expression</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>ExpressionType</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Global</td><td> (Inherited from CompiledExpression(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>LambdaExpression</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>StringToParse</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>TypeRegistry</td><td> (Inherited from ExpressionCompiler.)</td></tr></table>&nbsp;
<a href="#valueexpressionparser-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>BuildTree</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Call</td><td> (Inherited from CompiledExpression(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>ClearCompiledMethod</td><td> (Inherited from CompiledExpression(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Compile()</td><td> (Inherited from CompiledExpression(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Compile``1(String[])</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CompileCall</td><td> (Inherited from CompiledExpression(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComponentModel_ValueExpressionParser_DeriveExpression">DeriveExpression</a></td><td>
Derives an expression based on *member* info with any `this` keywords properly referencing <a href="P_GSF_ComponentModel_ValueExpressionScopeBase_1_Instance">Instance</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Eval</td><td> (Inherited from CompiledExpression(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GenerateLambda``2</td><td> (Inherited from CompiledExpression(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComponentModel_ValueExpressionParser_HasThisKeywords">HasThisKeywords</a></td><td>
Returns a flag that determines if the "this" keyword exists with the specified *expression*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComponentModel_ValueExpressionParser_1_Parse">Parse</a></td><td>
Parses the expression with the provided parameter expression *scope* and optional *typeRegistry*.
 (Inherited from <a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComponentModel_ValueExpressionParser_ReplaceThisKeywords">ReplaceThisKeywords</a></td><td>
Replaces references to "this" keyword with a specified *fieldName*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ScopeCompile</td><td> (Inherited from CompiledExpression(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ScopeCompileCall</td><td> (Inherited from CompiledExpression(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ScopeParse</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>WrapExpression(Expression, Boolean)</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>WrapExpression``1(Expression)</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>WrapExpressionCall``1</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>WrapToNull</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>WrapToVoid</td><td> (Inherited from ExpressionCompiler.)</td></tr></table>&nbsp;
<a href="#valueexpressionparser-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td>Parser</td><td> (Inherited from ExpressionCompiler.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td>Pstr</td><td> (Inherited from ExpressionCompiler.)</td></tr></table>&nbsp;
<a href="#valueexpressionparser-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#valueexpressionparser-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />