# ShortTime Structure
 

Represents a high resolution time that is very granular but may drift if trying to accurately measure long time durations (Such as hours). This time is not adjusted with changes to the system clock. Typical clock drifts by about 2-3 ms per minute as apposed to 0.4ms per minute for standard DateTime.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public struct ShortTime : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ShortTime>
```

**VB**<br />
``` VB
Public Structure ShortTime
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of ShortTime)
```

**C++**<br />
``` C++
public value class ShortTime : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ShortTime>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ShortTime =  
    struct
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ShortTime>
    end
```

**JavaScript**<br />
``` JavaScript

```

The ShortTime type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_ShortTime_Now">Now</a></td><td>
The current time in ShortTime</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ShortTime_UtcTime">UtcTime</a></td><td>
Calculates the approximate <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> represented by this time.</td></tr></table>&nbsp;
<a href="#shorttime-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_Add">Add</a></td><td>
Adds timespan to this struct</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_AddMilliseconds">AddMilliseconds</a></td><td>
Adds milliseconds to this struct</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_AddSeconds">AddSeconds</a></td><td>
Adds seconds to this struct</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_AddTicks">AddTicks</a></td><td>
Adds ticks to this struct</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_Elapsed">Elapsed()</a></td><td>
Gets the time that has elapsed since the creation of this time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_Elapsed_1">Elapsed(ShortTime)</a></td><td>
The elapsed time</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_ElapsedMicroseconds">ElapsedMicroseconds()</a></td><td>
The elapsed time in microseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_ElapsedMicroseconds_1">ElapsedMicroseconds(ShortTime)</a></td><td>
The elapsed time in microseconds</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_ElapsedMilliseconds">ElapsedMilliseconds()</a></td><td>
The elapsed time in milliseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_ElapsedMilliseconds_1">ElapsedMilliseconds(ShortTime)</a></td><td>
The elapsed time in milliseconds</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_ElapsedSeconds">ElapsedSeconds()</a></td><td>
The elapsed time in seconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_ElapsedSeconds_1">ElapsedSeconds(ShortTime)</a></td><td>
The elapsed time in seconds</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_ElapsedTicks">ElapsedTicks()</a></td><td>
The elapsed time in ticks.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_ElapsedTicks_1">ElapsedTicks(ShortTime)</a></td><td>
The elapsed time in ticks</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_Equals_1">Equals(Object)</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_Equals">Equals(ShortTime)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ShortTime_ToString">ToString</a></td><td>
Shows the UTC time.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#shorttime-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ShortTime_op_Equality">Equality</a></td><td>
Are 2 times equal</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ShortTime_op_GreaterThan">GreaterThan</a></td><td>
Tests Greather Than</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ShortTime_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Tests Greater than or equal Than</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ShortTime_op_Inequality">Inequality</a></td><td>
Are 2 times not equal</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ShortTime_op_LessThan">LessThan</a></td><td>
Tests Less Than</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ShortTime_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Tests Less Than or equal</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ShortTime_op_Subtraction">Subtraction</a></td><td>
Subtracts two times.</td></tr></table>&nbsp;
<a href="#shorttime-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#shorttime-structure">Back to Top</a>

## Remarks
Call times are about 40+ million calls per second.

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />