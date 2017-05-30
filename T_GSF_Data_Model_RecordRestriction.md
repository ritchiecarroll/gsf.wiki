# RecordRestriction Class
 

Defines a parameterized record restriction that can be applied to queries.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Data.Model.RecordRestriction<br />
**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class RecordRestriction : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><RecordRestriction>
```

**VB**<br />
``` VB
Public Class RecordRestriction
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of RecordRestriction)
```

**C++**<br />
``` C++
public ref class RecordRestriction : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><RecordRestriction^>
```

**F#**<br />
``` F#
type RecordRestriction =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><RecordRestriction>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Data.Model.RecordRestriction = function();

Type.createClass(
	'GSF.Data.Model.RecordRestriction',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>);
```

The RecordRestriction type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_RecordRestriction__ctor">RecordRestriction</a></td><td>
Creates a new parameterized RecordRestriction with the specified SQL filter expression and parameters.</td></tr></table>&nbsp;
<a href="#recordrestriction-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Data_Model_RecordRestriction_Item">Item</a></td><td>
Gets or sets <a href="F_GSF_Data_Model_RecordRestriction_Parameters">Parameters</a> field value for the specified *index*.</td></tr></table>&nbsp;
<a href="#recordrestriction-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_RecordRestriction_Clone">Clone()</a></td><td>
Creates a deep copy of this record restriction.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_RecordRestriction_Clone_1">Clone(RecordRestriction)</a></td><td>
Creates a deep copy of the *source* record restriction.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_RecordRestriction_CombineAnd">CombineAnd</a></td><td>
Combines two record restrictions with an AND condition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_RecordRestriction_CombineOr">CombineOr</a></td><td>
Combines two record restrictions with an OR condition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_RecordRestriction_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified object is equal to the current object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_RecordRestriction_Equals">Equals(RecordRestriction)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Data_Model_RecordRestriction_GetHashCode">GetHashCode</a></td><td>
Serves as the default hash function.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#recordrestriction-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_RecordRestriction_op_Addition">Addition</a></td><td>
Combines two record restrictions with an AND condition.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_RecordRestriction_op_BitwiseAnd">BitwiseAnd</a></td><td>
Combines two record restrictions with an AND condition.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_RecordRestriction_op_BitwiseOr">BitwiseOr</a></td><td>
Combines two record restrictions with an OR condition.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_RecordRestriction_op_Equality">Equality</a></td><td>
Compares to record restrictions for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_RecordRestriction_op_Implicit">Implicit(String to RecordRestriction)</a></td><td>
Implicitly converts a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> based filter expression into a RecordRestriction.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Data_Model_RecordRestriction_op_Inequality">Inequality</a></td><td>
Compares to record restrictions for inequality.</td></tr></table>&nbsp;
<a href="#recordrestriction-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Data_Model_RecordRestriction_FilterExpression">FilterExpression</a></td><td>
Defines filter SQL expression for restriction as a composite format string - does not include WHERE. When escaping is needed for field names, use standard ANSI quotes.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Data_Model_RecordRestriction_Parameters">Parameters</a></td><td>
Defines restriction parameter values.</td></tr></table>&nbsp;
<a href="#recordrestriction-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#recordrestriction-class">Back to Top</a>

## Remarks
For versatility, values in the <a href="F_GSF_Data_Model_RecordRestriction_Parameters">Parameters</a> array are mutable, however, this makes the array vulnerable to unintended updates for long-lived instances. Consequently, the normal use-case of record restriction instances should be considered temporal. If an instance needs to be cached, consider use of the <a href="M_GSF_Data_Model_RecordRestriction_Clone">Clone()</a> function to reduce risk of unintended array updates.

## See Also


#### Reference
<a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />