# Length Structure
 

Represents a length measurement, in meters, as a double-precision floating-point number.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public struct Length : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Length>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Length>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Structure Length
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of Length), 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of Length), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public value class Length : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Length>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Length>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type Length =  
    struct
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Length>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Length>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>>
    end
```

**JavaScript**<br />
``` JavaScript

```

The Length type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length__ctor">Length</a></td><td>
Creates a new Length.</td></tr></table>&nbsp;
<a href="#length-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_CompareTo_1">CompareTo(Double)</a></td><td>
Compares this instance to a specified <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_CompareTo_2">CompareTo(Object)</a></td><td>
Compares this instance to a specified object and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_CompareTo">CompareTo(Length)</a></td><td>
Compares this instance to a specified Length and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_Equals_1">Equals(Double)</a></td><td>
Returns a value indicating whether this instance is equal to a specified <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_Equals_2">Equals(Object)</a></td><td>
Returns a value indicating whether this instance is equal to a specified object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_Equals">Equals(Length)</a></td><td>
Returns a value indicating whether this instance is equal to a specified Length value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_FromFeet">FromFeet</a></td><td>
Creates a new Length value from the specified *value* in feet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_FromInches">FromInches</a></td><td>
Creates a new Length value from the specified *value* in inches.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_FromLightSeconds">FromLightSeconds</a></td><td>
Creates a new Length value from the specified *value* in light-seconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_FromMiles">FromMiles</a></td><td>
Creates a new Length value from the specified *value* in miles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_FromNauticalMiles">FromNauticalMiles</a></td><td>
Creates a new Length value from the specified *value* in nautical miles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_FromUSSurveyFeet">FromUSSurveyFeet</a></td><td>
Creates a new Length value from the specified *value* in US survey feet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_FromUSSurveyMiles">FromUSSurveyMiles</a></td><td>
Creates a new Length value from the specified *value* in US survey miles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_FromYards">FromYards</a></td><td>
Creates a new Length value from the specified *value* in yards.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_GetTypeCode">GetTypeCode</a></td><td>
Returns the <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> for value type <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_Parse">Parse(String)</a></td><td>
Converts the string representation of a number to its Length equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_Parse_1">Parse(String, NumberStyles)</a></td><td>
Converts the string representation of a number in a specified style to its Length equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_Parse_3">Parse(String, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified culture-specific format to its Length equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_Parse_2">Parse(String, NumberStyles, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its Length equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToFeet">ToFeet</a></td><td>
Gets the Length value in feet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToInches">ToInches</a></td><td>
Gets the Length value in inches.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToLightSeconds">ToLightSeconds</a></td><td>
Gets the Length value in light-seconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToMiles">ToMiles</a></td><td>
Gets the Length value in miles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToNauticalMiles">ToNauticalMiles</a></td><td>
Gets the Length value in nautical miles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToString">ToString()</a></td><td>
Converts the numeric value of this instance to its equivalent string representation.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToString_1">ToString(IFormatProvider)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation using the specified culture-specific format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToString_2">ToString(String)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation, using the specified format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation using the specified format and culture-specific format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToUSSurveyFeet">ToUSSurveyFeet</a></td><td>
Gets the Length value in US survey feet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToUSSurveyMiles">ToUSSurveyMiles</a></td><td>
Gets the Length value in US survey miles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Length_ToYards">ToYards</a></td><td>
Gets the Length value in yards.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_TryParse">TryParse(String, Length)</a></td><td>
Converts the string representation of a number to its Length equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_TryParse_1">TryParse(String, NumberStyles, IFormatProvider, Length)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its Length equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr></table>&nbsp;
<a href="#length-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_Addition">Addition</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_Division">Division</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_Equality">Equality</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_Exponent">Exponent</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_GreaterThan">GreaterThan</a></td><td>
Returns true if left value is greater than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Returns true if left value is greater than or equal to right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_Implicit_1">Implicit(Double to Length)</a></td><td>
Implicitly converts value, represented in meters, to a Length.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_Implicit">Implicit(Length to Double)</a></td><td>
Implicitly converts Length, represented in meters, to a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_Inequality">Inequality</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_LessThan">LessThan</a></td><td>
Returns true if left value is less than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Returns true if left value is less or equal to than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_Modulus">Modulus</a></td><td>
Returns computed remainder after dividing first value by the second.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_Multiply">Multiply</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Length_op_Subtraction">Subtraction</a></td><td>
Returns computed difference of values.</td></tr></table>&nbsp;
<a href="#length-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_Length_MaxValue">MaxValue</a></td><td>
Represents the largest possible value of an Length. This field is constant.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_Length_MinValue">MinValue</a></td><td>
Represents the smallest possible value of an Length. This field is constant.</td></tr></table>&nbsp;
<a href="#length-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#length-structure">Back to Top</a>

## Remarks
This class behaves just like a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> representing a length in meters; it is implictly castable to and from a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> and therefore can be generally used "as" a double, but it has the advantage of handling conversions to and from other length representations, specifically inches, feet, yards, miles, US survey feet, US survey miles, light-seconds, and nautical miles. Metric conversions are handled simply by applying the needed <a href="T_GSF_Units_SI">SI</a> conversion factor, for example: 

## Examples
Convert length in meters to kilometers: 
```
public double GetKilometers(Length meters)
{
    return meters / SI.Kilo;
}
```
 This example converts feet to inches: 
```
public double GetFeet(double inches)
{
    return Length.FromInches(inches).ToFeet();
}
```


## See Also


#### Reference
<a href="N_GSF_Units">GSF.Units Namespace</a><br />