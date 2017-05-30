# AmendExpressionAttribute Class
 

Defines an attribute that will request amendment of a table name or field list with the specified text.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Data.Model.AmendExpressionAttribute<br />
**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Class, AllowMultiple = true)]
public sealed class AmendExpressionAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Class, AllowMultiple := true)>
Public NotInheritable Class AmendExpressionAttribute
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>::Class, AllowMultiple = true)]
public ref class AmendExpressionAttribute sealed : public <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Class, AllowMultiple = true)>]
type AmendExpressionAttribute =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Data.Model.AmendExpressionAttribute = function();

Type.createClass(
	'GSF.Data.Model.AmendExpressionAttribute',
	<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>);
```

The AmendExpressionAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_AmendExpressionAttribute__ctor">AmendExpressionAttribute(String)</a></td><td>
Creates a new AmendExpressionAttribute that will request application of *amendmentText* for any database.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_AmendExpressionAttribute__ctor_1">AmendExpressionAttribute(String, DatabaseType)</a></td><td>
Creates a new AmendExpressionAttribute that will request application of *amendmentText* for the specified *targetDatabaseType*.</td></tr></table>&nbsp;
<a href="#amendexpressionattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_AmendExpressionAttribute_AffixPosition">AffixPosition</a></td><td>
Gets or sets location for amendment application; defaults to <a href="T_GSF_Data_Model_AffixPosition">Suffix</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_AmendExpressionAttribute_AmendmentText">AmendmentText</a></td><td>
Gets or sets amendment text to be applied.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_AmendExpressionAttribute_StatementTypes">StatementTypes</a></td><td>
Gets or sets statement types for amendment application; defaults to <a href="T_GSF_Data_Model_StatementTypes">Select</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_AmendExpressionAttribute_TargetDatabaseType">TargetDatabaseType</a></td><td>
Gets target <a href="T_GSF_Data_DatabaseType">DatabaseType</a> for amendment application.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_AmendExpressionAttribute_TargetExpression">TargetExpression</a></td><td>
Gets or sets target expression for amendment application; defaults to <a href="T_GSF_Data_Model_TargetExpression">TableName</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sa1bf03e" target="_blank">TypeId</a></td><td>
When implemented in a derived class, gets a unique identifier for this <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr></table>&nbsp;
<a href="#amendexpressionattribute-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/09ds241w" target="_blank">Equals</a></td><td>
Returns a value that indicates whether this instance is equal to a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/365e1bxs" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tbkb5x6t" target="_blank">IsDefaultAttribute</a></td><td>
When overridden in a derived class, indicates whether the value of this instance is the default value for the derived class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wy7chz44" target="_blank">Match</a></td><td>
When overridden in a derived class, returns a value that indicates whether this instance equals a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#amendexpressionattribute-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#amendexpressionattribute-class">Back to Top</a>

## Remarks

As an example, this can be used to add table hints, e.g., `WITH (NOLOCK)`, for select statements in SQL Server.

Applying the AmendExpressionAttribute to a modeled table with no specified database type parameter will be meant to infer that the amendment be used for all database types. Using a specific database type as a parameter to the attribute, e.g., `[AmendExpression("WITH (NOLOCK)", DatabaseType.SQLServer)]`, means the amendment text will only be applied to the specific database - however, the attribute allows multiple instances on the same identifier so you could specify that amendment application only be applied to two databases: 
```
[AmendExpression("AS T1", DatabaseType.SQLServer), AmendExpression("AS T1", DatabaseType.MySQL)]
```
 Other parameters exist to fully customize target expression, set affix position and specify statement types: 
```
[AmendExpression("TOP 200",
    TargetExpression = TargetExpression.FieldList,
    AffixPosition = AffixPosition.Prefix,
    StatementTypes = StatementTypes.SelectSet)]
```



## See Also


#### Reference
<a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />