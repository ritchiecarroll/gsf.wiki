# UnixTimeTag Class
 

Represents a standard Unix timetag.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_TimeTagBase">GSF.TimeTagBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.UnixTimeTag<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class UnixTimeTag : <a href="T_GSF_TimeTagBase">TimeTagBase</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class UnixTimeTag
	Inherits <a href="T_GSF_TimeTagBase">TimeTagBase</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class UnixTimeTag : public <a href="T_GSF_TimeTagBase">TimeTagBase</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type UnixTimeTag =  
    class
        inherit <a href="T_GSF_TimeTagBase">TimeTagBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.UnixTimeTag = function();

Type.createClass(
	'GSF.UnixTimeTag',
	<a href="T_GSF_TimeTagBase">GSF.TimeTagBase</a>);
```

The UnixTimeTag type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UnixTimeTag__ctor_1">UnixTimeTag(Decimal)</a></td><td>
Creates a new UnixTimeTag, given number of seconds since 1/1/1970.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UnixTimeTag__ctor_3">UnixTimeTag(UInt32)</a></td><td>
Creates a new UnixTimeTag, given number of seconds since 1/1/1970.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UnixTimeTag__ctor">UnixTimeTag(Ticks)</a></td><td>
Creates a new UnixTimeTag, given specified <a href="T_GSF_Ticks">Ticks</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_UnixTimeTag__ctor_2">UnixTimeTag(SerializationInfo, StreamingContext)</a></td><td>
Creates a new UnixTimeTag from serialization parameters.</td></tr></table>&nbsp;
<a href="#unixtimetag-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeTagBase_BaseDateOffsetTicks">BaseDateOffsetTicks</a></td><td>
Gets ticks representing the absolute minimum time of this timetag implementation.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeTagBase_Value">Value</a></td><td>
Gets or sets number of seconds (including any fractional seconds) since base time.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr></table>&nbsp;
<a href="#unixtimetag-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_CompareTo_1">CompareTo(DateTime)</a></td><td>
Compares the <a href="T_GSF_TimeTagBase">TimeTagBase</a> with a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_CompareTo_2">CompareTo(Object)</a></td><td>
Compares the <a href="T_GSF_TimeTagBase">TimeTagBase</a> with the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_CompareTo">CompareTo(TimeTagBase)</a></td><td>
Compares the <a href="T_GSF_TimeTagBase">TimeTagBase</a> with another <a href="T_GSF_TimeTagBase">TimeTagBase</a>.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_Equals_1">Equals(DateTime)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> is equal to the current <a href="T_GSF_TimeTagBase">TimeTagBase</a>.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_Equals_2">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="T_GSF_TimeTagBase">TimeTagBase</a>.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_Equals">Equals(TimeTagBase)</a></td><td>
Determines whether the specified <a href="T_GSF_TimeTagBase">TimeTagBase</a> is equal to the current <a href="T_GSF_TimeTagBase">TimeTagBase</a>.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current <a href="T_GSF_TimeTagBase">TimeTagBase</a>.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_ToDateTime">ToDateTime</a></td><td>
Returns standard .NET <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> representation for timetag.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_ToString">ToString()</a></td><td>
Returns basic textual representation for timetag.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_ToString_1">ToString(IFormatProvider)</a></td><td>
Returns textual representation for timetag using the specified *provider*.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_ToString_2">ToString(String)</a></td><td>
Returns textual representation for timetag in the specified *format*.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeTagBase_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Returns textual representation for timetag in the specified *format* using the specified *provider*.
 (Inherited from <a href="T_GSF_TimeTagBase">TimeTagBase</a>.)</td></tr></table>&nbsp;
<a href="#unixtimetag-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_UnixTimeTag_BaseTicks">BaseTicks</a></td><td>
Number of ticks since 1/1/1970.</td></tr></table>&nbsp;
<a href="#unixtimetag-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#unixtimetag-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />