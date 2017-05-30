# TimeTagBase Class
 

Represents the base class for alternate timetag implementations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeTagBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_TimeTag">GSF.Historian.TimeTag</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_NtpTimeTag">GSF.NtpTimeTag</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_UnixTimeTag">GSF.UnixTimeTag</a><br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public abstract class TimeTagBase : <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><TimeTagBase>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><TimeTagBase>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public MustInherit Class TimeTagBase
	Implements <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of TimeTagBase), 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of TimeTagBase), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>), 
	<a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class TimeTagBase abstract : <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><TimeTagBase^>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><TimeTagBase^>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type TimeTagBase =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><TimeTagBase>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><TimeTagBase>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeTagBase = function();

Type.createClass(
	'GSF.TimeTagBase',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>);
```

The TimeTagBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeTagBase__ctor">TimeTagBase(Int64, Ticks)</a></td><td>
Creates a new TimeTagBase, given standard .NET <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeTagBase__ctor_1">TimeTagBase(Int64, Decimal)</a></td><td>
Creates a new TimeTagBase, given number base time (in ticks) and seconds since base time.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeTagBase__ctor_2">TimeTagBase(SerializationInfo, StreamingContext)</a></td><td>
Creates a new TimeTagBase from serialization parameters.</td></tr></table>&nbsp;
<a href="#timetagbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeTagBase_BaseDateOffsetTicks">BaseDateOffsetTicks</a></td><td>
Gets ticks representing the absolute minimum time of this timetag implementation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeTagBase_Value">Value</a></td><td>
Gets or sets number of seconds (including any fractional seconds) since base time.</td></tr></table>&nbsp;
<a href="#timetagbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_CompareTo_1">CompareTo(DateTime)</a></td><td>
Compares the TimeTagBase with a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_CompareTo_2">CompareTo(Object)</a></td><td>
Compares the TimeTagBase with the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_CompareTo">CompareTo(TimeTagBase)</a></td><td>
Compares the TimeTagBase with another TimeTagBase.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_Equals_1">Equals(DateTime)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> is equal to the current TimeTagBase.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_Equals_2">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current TimeTagBase.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_Equals">Equals(TimeTagBase)</a></td><td>
Determines whether the specified TimeTagBase is equal to the current TimeTagBase.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current TimeTagBase.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_ToDateTime">ToDateTime</a></td><td>
Returns standard .NET <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> representation for timetag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_ToString">ToString()</a></td><td>
Returns basic textual representation for timetag.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_ToString_1">ToString(IFormatProvider)</a></td><td>
Returns textual representation for timetag using the specified *provider*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_ToString_2">ToString(String)</a></td><td>
Returns textual representation for timetag in the specified *format*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Returns textual representation for timetag in the specified *format* using the specified *provider*.</td></tr></table>&nbsp;
<a href="#timetagbase-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_Equality_2">Equality(DateTime, TimeTagBase)</a></td><td>
Returns true if *value1* is equal to *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_Equality">Equality(TimeTagBase, TimeTagBase)</a></td><td>
Returns true if *value1* is equal to *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_Equality_1">Equality(TimeTagBase, DateTime)</a></td><td>
Returns true if *value1* is equal to *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_GreaterThan_2">GreaterThan(DateTime, TimeTagBase)</a></td><td>
Returns true if *value1* is greater than *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_GreaterThan">GreaterThan(TimeTagBase, TimeTagBase)</a></td><td>
Returns true if *value1* is greater than *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_GreaterThan_1">GreaterThan(TimeTagBase, DateTime)</a></td><td>
Returns true if *value1* is greater than *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_GreaterThanOrEqual_2">GreaterThanOrEqual(DateTime, TimeTagBase)</a></td><td>
Returns true if *value1* is greater than or equal to *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_GreaterThanOrEqual">GreaterThanOrEqual(TimeTagBase, TimeTagBase)</a></td><td>
Returns true if *value1* is greater than or equal to *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_GreaterThanOrEqual_1">GreaterThanOrEqual(TimeTagBase, DateTime)</a></td><td>
Returns true if *value1* is greater than or equal to *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_Inequality_2">Inequality(DateTime, TimeTagBase)</a></td><td>
Returns true if *value1* is not equal to *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_Inequality">Inequality(TimeTagBase, TimeTagBase)</a></td><td>
Returns true if *value1* is not equal to *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_Inequality_1">Inequality(TimeTagBase, DateTime)</a></td><td>
Returns true if *value1* is not equal to *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_LessThan_2">LessThan(DateTime, TimeTagBase)</a></td><td>
Returns true if *value1* is less than *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_LessThan">LessThan(TimeTagBase, TimeTagBase)</a></td><td>
Returns true if *value1* is less than *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_LessThan_1">LessThan(TimeTagBase, DateTime)</a></td><td>
Returns true if *value1* is less than *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_LessThanOrEqual_2">LessThanOrEqual(DateTime, TimeTagBase)</a></td><td>
Returns true if *value1* is less than or equal to *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_LessThanOrEqual">LessThanOrEqual(TimeTagBase, TimeTagBase)</a></td><td>
Returns true if *value1* is less than or equal to *value2*.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeTagBase_op_LessThanOrEqual_1">LessThanOrEqual(TimeTagBase, DateTime)</a></td><td>
Returns true if *value1* is less than or equal to *value2*.</td></tr></table>&nbsp;
<a href="#timetagbase-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeTagBase_DefaultFormat">DefaultFormat</a></td><td>
Default format for TimeTagBase implementations.</td></tr></table>&nbsp;
<a href="#timetagbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#timetagbase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />