# SignalReference Structure
 

Represents a signal that can be referenced by its constituent components.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public struct SignalReference : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><SignalReference>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><SignalReference>
```

**VB**<br />
``` VB
Public Structure SignalReference
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of SignalReference), <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of SignalReference)
```

**C++**<br />
``` C++
public value class SignalReference : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><SignalReference>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><SignalReference>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type SignalReference =  
    struct
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><SignalReference>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><SignalReference>
    end
```

**JavaScript**<br />
``` JavaScript

```

The SignalReference type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_SignalReference__ctor">SignalReference</a></td><td>
Creates a new SignalReference.</td></tr></table>&nbsp;
<a href="#signalreference-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_SignalReference_CompareTo_1">CompareTo(Object)</a></td><td>
Compares the current object with another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_SignalReference_CompareTo">CompareTo(SignalReference)</a></td><td>
Compares the current object with another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_SignalReference_Equals_1">Equals(Object)</a></td><td>
Indicates whether the current object is equal to another object of the same type.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_SignalReference_Equals">Equals(SignalReference)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_SignalReference_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this SignalReference.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_SignalReference_ToString">ToString()</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current SignalReference.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_SignalReference_ToString_1">ToString(String, SignalKind)</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the specified *acronym* and <a href="T_GSF_Units_EE_SignalKind">SignalKind</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_SignalReference_ToString_2">ToString(String, SignalKind, Int32)</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the specified *acronym*, <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> and *index*.</td></tr></table>&nbsp;
<a href="#signalreference-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_SignalReference_op_Equality">Equality</a></td><td>
Compares two SignalReference values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_SignalReference_op_GreaterThan">GreaterThan</a></td><td>
Returns true if left SignalReference value is greater than right SignalReference value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_SignalReference_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Returns true if left SignalReference value is greater than or equal to right SignalReference value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_SignalReference_op_Inequality">Inequality</a></td><td>
Compares two SignalReference values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_SignalReference_op_LessThan">LessThan</a></td><td>
Returns true if left SignalReference value is less than right SignalReference value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_SignalReference_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Returns true if left SignalReference value is less than or equal to right SignalReference value.</td></tr></table>&nbsp;
<a href="#signalreference-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Units_EE_SignalReference_Acronym">Acronym</a></td><td>
Gets or sets the acronym of this SignalReference.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Units_EE_SignalReference_CellIndex">CellIndex</a></td><td>
Gets or sets the cell index, if applicable, of this SignalReference.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Units_EE_SignalReference_Index">Index</a></td><td>
Gets or sets the signal index of this SignalReference.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Units_EE_SignalReference_Kind">Kind</a></td><td>
Gets or sets the <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> of this SignalReference.</td></tr></table>&nbsp;
<a href="#signalreference-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#signalreference-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />