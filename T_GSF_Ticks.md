# Ticks Structure
 

Represents an instant in time, or time period, as a 64-bit signed integer with a value that is expressed as the number of 100-nanosecond intervals that have elapsed since 12:00:00 midnight, January 1, 0001.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public struct Ticks : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Ticks>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a>>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Ticks>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Structure Ticks
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of Ticks), 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>), <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>), <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>), 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of Ticks), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>), 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public value class Ticks : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Ticks>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Ticks>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type Ticks =  
    struct
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Ticks>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Ticks>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>>
    end
```

**JavaScript**<br />
``` JavaScript

```

The Ticks type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks__ctor">Ticks(DateTime)</a></td><td>
Creates a new Ticks.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks__ctor_1">Ticks(Int64)</a></td><td>
Creates a new Ticks.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks__ctor_2">Ticks(TimeSpan)</a></td><td>
Creates a new Ticks.</td></tr></table>&nbsp;
<a href="#ticks-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_AlignToMicrosecondDistribution">AlignToMicrosecondDistribution</a></td><td>
Returns a floor-aligned microsecond distribution timestamp for given *timestamp*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_AlignToMillisecondDistribution">AlignToMillisecondDistribution</a></td><td>
Returns a floor-aligned millisecond distribution timestamp for given *timestamp*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_AlignToSubsecondDistribution">AlignToSubsecondDistribution</a></td><td>
Returns a floor-aligned sub-second distribution timestamp for given *timestamp*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_BaselinedTimestamp">BaselinedTimestamp</a></td><td>
Creates a new Ticks value that represents a base-lined timestamp, in 100-nanoseconds intervals, that begins at the beginning of the specified time interval.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_CompareTo_1">CompareTo(DateTime)</a></td><td>
Compares this instance to a specified <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_CompareTo_2">CompareTo(Int64)</a></td><td>
Compares this instance to a specified <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_CompareTo_3">CompareTo(Object)</a></td><td>
Compares this instance to a specified object and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_CompareTo_4">CompareTo(TimeSpan)</a></td><td>
Compares this instance to a specified <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_CompareTo">CompareTo(Ticks)</a></td><td>
Compares this instance to a specified Ticks and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_DistanceBeyondSecond">DistanceBeyondSecond</a></td><td>
Gets the distance, in 100-nanoseconds intervals, beyond the top of the second in the timestamp represented by the Ticks.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_Equals_1">Equals(DateTime)</a></td><td>
Returns a value indicating whether this instance is equal to a specified <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_Equals_2">Equals(Int64)</a></td><td>
Returns a value indicating whether this instance is equal to a specified <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_Equals_3">Equals(Object)</a></td><td>
Returns a value indicating whether this instance is equal to a specified object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_Equals_4">Equals(TimeSpan)</a></td><td>
Returns a value indicating whether this instance is equal to a specified <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_Equals">Equals(Ticks)</a></td><td>
Returns a value indicating whether this instance is equal to a specified Ticks value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_FromMicroseconds">FromMicroseconds</a></td><td>
Creates a new Ticks from the specified *value* in microseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_FromMilliseconds">FromMilliseconds</a></td><td>
Creates a new Ticks from the specified *value* in milliseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_FromSeconds">FromSeconds</a></td><td>
Creates a new Ticks from the specified *value* in seconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_GetTypeCode">GetTypeCode</a></td><td>
Returns the <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> for value type <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_LocalTimeIsValid_1">LocalTimeIsValid(Double, Double)</a></td><td>
Determines if time, represented by Ticks value in local time, is valid by comparing it to the system clock.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_LocalTimeIsValid">LocalTimeIsValid(Ticks, Ticks)</a></td><td>
Determines if time, represented by Ticks value in local time, is valid by comparing it to the system clock.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_MicrosecondDistribution">MicrosecondDistribution</a></td><td>
Gets a sub-second time distribution in microseconds for the specified *samplesPerSecond*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_MillisecondDistribution">MillisecondDistribution</a></td><td>
Gets a sub-second time distribution in milliseconds for the specified *samplesPerSecond*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_Parse">Parse(String)</a></td><td>
Converts the string representation of a number to its Ticks equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_Parse_1">Parse(String, NumberStyles)</a></td><td>
Converts the string representation of a number in a specified style to its Ticks equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_Parse_3">Parse(String, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified culture-specific format to its Ticks equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_Parse_2">Parse(String, NumberStyles, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its Ticks equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_RoundToSubsecondDistribution">RoundToSubsecondDistribution</a></td><td>
Returns the nearest sub-second distribution timestamp for given *timestamp*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_SubsecondDistribution">SubsecondDistribution</a></td><td>
Gets a sub-second time distribution in Ticks for the specified *samplesPerSecond*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_TimeIsValid">TimeIsValid(Ticks, Ticks, Ticks)</a></td><td>
Determines if time, represented by Ticks value, is valid by comparing it to the specified current time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_TimeIsValid_1">TimeIsValid(Ticks, Double, Double)</a></td><td>
Determines if time, represented by Ticks value, is valid by comparing it to the specified current time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_ToElapsedTimeString">ToElapsedTimeString()</a></td><td>
Converts the Ticks value into a textual representation of years, days, hours, minutes and seconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_ToElapsedTimeString_1">ToElapsedTimeString(Int32, Double)</a></td><td>
Converts the Ticks value into a textual representation of years, days, hours, minutes and seconds with the specified number of fractional digits.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_ToElapsedTimeString_2">ToElapsedTimeString(Int32, String[], Double)</a></td><td>
Converts the Ticks value into a textual representation of years, days, hours, minutes and seconds with the specified number of fractional digits given string array of time names.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_ToMicroseconds">ToMicroseconds()</a></td><td>
Gets the Ticks value in equivalent number of microseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_ToMicroseconds_1">ToMicroseconds(Ticks)</a></td><td>
Converts *value*, in 100-nanosecond tick intervals, to microseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_ToMilliseconds">ToMilliseconds()</a></td><td>
Gets the Ticks value in equivalent number of milliseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_ToMilliseconds_1">ToMilliseconds(Ticks)</a></td><td>
Converts *value*, in 100-nanosecond tick intervals, to milliseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_ToSeconds">ToSeconds()</a></td><td>
Gets the Ticks value in equivalent number of seconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_ToSeconds_1">ToSeconds(Ticks)</a></td><td>
Converts *value*, in 100-nanosecond tick intervals, to seconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_ToString">ToString()</a></td><td>
Converts the value of the Ticks value to its equivalent <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> string representation.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_ToString_1">ToString(IFormatProvider)</a></td><td>
Converts the Ticks value to its equivalent string representation, using the specified culture-specific <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_ToString_2">ToString(String)</a></td><td>
Converts the Ticks value to its equivalent string representation, using the specified <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Converts the Ticks value to its equivalent string representation, using specified format and culture-specific <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_TryParse">TryParse(String, Ticks)</a></td><td>
Converts the string representation of a number to its Ticks equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_TryParse_1">TryParse(String, NumberStyles, IFormatProvider, Ticks)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its Ticks equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_UtcTimeIsValid_1">UtcTimeIsValid(Double, Double)</a></td><td>
Determines if time, represented by Ticks value in UTC time, is valid by comparing it to the system clock.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Ticks_UtcTimeIsValid">UtcTimeIsValid(Ticks, Ticks)</a></td><td>
Determines if time, represented by Ticks value in UTC time, is valid by comparing it to the system clock.</td></tr></table>&nbsp;
<a href="#ticks-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Addition">Addition</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_BitwiseAnd">BitwiseAnd</a></td><td>
Returns logical bitwise AND of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_BitwiseOr">BitwiseOr</a></td><td>
Returns logical bitwise OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Division">Division</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Equality">Equality</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_ExclusiveOr">ExclusiveOr</a></td><td>
Returns logical bitwise exclusive-OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Exponent">Exponent</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_False">False</a></td><td>
Returns true if value is equal to zero.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_GreaterThan">GreaterThan</a></td><td>
Returns true if left value is greater than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Returns true if left value is greater than or equal to right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Implicit_6">Implicit(DateTime to Ticks)</a></td><td>
Implicitly converts value, represented as a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>, to a Ticks.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Implicit_7">Implicit(Int64 to Ticks)</a></td><td>
Implicitly converts value, represented in ticks, to a Ticks.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Implicit_8">Implicit(TimeSpan to Ticks)</a></td><td>
Implicitly converts value, represented as a <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>, to a Ticks.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Implicit">Implicit(Ticks to Int64)</a></td><td>
Implicitly converts Ticks, represented in ticks, to an <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Implicit_1">Implicit(Ticks to DateTime)</a></td><td>
Implicitly converts Ticks, represented in ticks, to a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Implicit_2">Implicit(Ticks to TimeSpan)</a></td><td>
Implicitly converts Ticks, represented in ticks, to a <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Implicit_3">Implicit(Ticks to NtpTimeTag)</a></td><td>
Implicitly converts Ticks, represented in ticks, to an <a href="T_GSF_NtpTimeTag">NtpTimeTag</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Implicit_4">Implicit(Ticks to UnixTimeTag)</a></td><td>
Implicitly converts Ticks, represented in ticks, to a <a href="T_GSF_UnixTimeTag">UnixTimeTag</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Implicit_5">Implicit(TimeTagBase to Ticks)</a></td><td>
Implicitly converts value, represented as a <a href="T_GSF_TimeTagBase">TimeTagBase</a>, to a Ticks.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Inequality">Inequality</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_LeftShift">LeftShift</a></td><td>
Returns value after left shifts of first value by the number of bits specified by second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_LessThan">LessThan</a></td><td>
Returns true if left value is less than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Returns true if left value is less or equal to than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Modulus">Modulus</a></td><td>
Returns computed remainder after dividing first value by the second.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Multiply">Multiply</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_OnesComplement">OnesComplement</a></td><td>
Returns bitwise complement of value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_RightShift">RightShift</a></td><td>
Returns value after right shifts of first value by the number of bits specified by second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_Subtraction">Subtraction</a></td><td>
Returns computed difference of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Ticks_op_True">True</a></td><td>
Returns true if value is not zero.</td></tr></table>&nbsp;
<a href="#ticks-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Ticks_MaxValue">MaxValue</a></td><td>
Represents the largest possible value of a Ticks. This field is constant.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Ticks_MinValue">MinValue</a></td><td>
Represents the smallest possible value of a Ticks. This field is constant.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Ticks_PerDay">PerDay</a></td><td>
Number of 100-nanosecond ticks in one day.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Ticks_PerHour">PerHour</a></td><td>
Number of 100-nanosecond ticks in one hour.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Ticks_PerMicrosecond">PerMicrosecond</a></td><td>
Number of 100-nanosecond ticks in one microsecond.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Ticks_PerMillisecond">PerMillisecond</a></td><td>
Number of 100-nanosecond ticks in one millisecond.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Ticks_PerMinute">PerMinute</a></td><td>
Number of 100-nanosecond ticks in one minute.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Ticks_PerSecond">PerSecond</a></td><td>
Number of 100-nanosecond ticks in one second.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Ticks_Value">Value</a></td><td>
Time value stored in ticks.</td></tr></table>&nbsp;
<a href="#ticks-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#ticks-structure">Back to Top</a>

## Remarks

Ticks can represent an "instant in time" and therefore can be used exactly like a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>. The difference between Ticks and <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> is that Ticks is essentially a long integer (i.e., an <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>) which represents the number of ticks that have elapsed since 12:00:00 midnight, January 1, 0001 with each tick having a resolution of 100-nanoseconds. You would use Ticks in places where you needed to directly represent time in high-resolution, i.e., time with sub-second accuracy, using an object that will act like a long integer but handle time conversions. Ticks can also represent a "time period" (e.g., the number of ticks elapsed since a process started) and thus can also be used like a <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>; when used in this manner the <a href="M_GSF_Ticks_ToElapsedTimeString">ToElapsedTimeString()</a> method can be used to convert the Ticks value into a handy textual representation of elapsed years, days, hours, minutes and seconds or sub-seconds.

This class behaves just like an <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> representing a time in ticks; it is implicitly castable to and from an <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> and therefore can be generally used "as" an Int64 directly. It is also implicitly castable to and from a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>, a <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>, an <a href="T_GSF_NtpTimeTag">NtpTimeTag</a> and a <a href="T_GSF_UnixTimeTag">UnixTimeTag</a>.


## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />