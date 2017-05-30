# Temperature Structure
 

Represents a temperature, in kelvin, as a double-precision floating-point number.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public struct Temperature : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Temperature>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Temperature>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Structure Temperature
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of Temperature), 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of Temperature), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public value class Temperature : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Temperature>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Temperature>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type Temperature =  
    struct
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Temperature>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Temperature>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>>
    end
```

**JavaScript**<br />
``` JavaScript

```

The Temperature type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature__ctor">Temperature</a></td><td>
Creates a new Temperature.</td></tr></table>&nbsp;
<a href="#temperature-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_CompareTo_1">CompareTo(Double)</a></td><td>
Compares this instance to a specified <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_CompareTo_2">CompareTo(Object)</a></td><td>
Compares this instance to a specified object and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_CompareTo">CompareTo(Temperature)</a></td><td>
Compares this instance to a specified Temperature and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_Equals_1">Equals(Double)</a></td><td>
Returns a value indicating whether this instance is equal to a specified <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_Equals_2">Equals(Object)</a></td><td>
Returns a value indicating whether this instance is equal to a specified object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_Equals">Equals(Temperature)</a></td><td>
Returns a value indicating whether this instance is equal to a specified Temperature value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_FromCelsius">FromCelsius</a></td><td>
Creates a new Temperature value from the specified *value* in Celsius.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_FromDelisle">FromDelisle</a></td><td>
Creates a new Temperature value from the specified *value* in Delisle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_FromFahrenheit">FromFahrenheit</a></td><td>
Creates a new Temperature value from the specified *value* in Fahrenheit.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_FromNewton">FromNewton</a></td><td>
Creates a new Temperature value from the specified *value* in Newton.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_FromRankine">FromRankine</a></td><td>
Creates a new Temperature value from the specified *value* in Rankine.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_FromRéaumur">FromRéaumur</a></td><td>
Creates a new Temperature value from the specified *value* in Réaumur.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_FromRømer">FromRømer</a></td><td>
Creates a new Temperature value from the specified *value* in Rømer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_GetTypeCode">GetTypeCode</a></td><td>
Returns the <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> for value type <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_Parse">Parse(String)</a></td><td>
Converts the string representation of a number to its Temperature equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_Parse_1">Parse(String, NumberStyles)</a></td><td>
Converts the string representation of a number in a specified style to its Temperature equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_Parse_3">Parse(String, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified culture-specific format to its Temperature equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_Parse_2">Parse(String, NumberStyles, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its Temperature equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_ToCelsius">ToCelsius</a></td><td>
Gets the Temperature value in Celsius.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_ToDelisle">ToDelisle</a></td><td>
Gets the Temperature value in Delisle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_ToFahrenheit">ToFahrenheit</a></td><td>
Gets the Temperature value in Fahrenheit.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_ToNewton">ToNewton</a></td><td>
Gets the Temperature value in Newton.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_ToRankine">ToRankine</a></td><td>
Gets the Temperature value in Rankine.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_ToRéaumur">ToRéaumur</a></td><td>
Gets the Temperature value in Réaumur.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_ToRømer">ToRømer</a></td><td>
Gets the Temperature value in Rømer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_ToString">ToString()</a></td><td>
Converts the numeric value of this instance to its equivalent string representation.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_ToString_1">ToString(IFormatProvider)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation using the specified culture-specific format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_ToString_2">ToString(String)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation, using the specified format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Temperature_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation using the specified format and culture-specific format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_TryParse">TryParse(String, Temperature)</a></td><td>
Converts the string representation of a number to its Temperature equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_TryParse_1">TryParse(String, NumberStyles, IFormatProvider, Temperature)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its Temperature equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr></table>&nbsp;
<a href="#temperature-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_Addition">Addition</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_Division">Division</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_Equality">Equality</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_Exponent">Exponent</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_GreaterThan">GreaterThan</a></td><td>
Returns true if left value is greater than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Returns true if left value is greater than or equal to right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_Implicit_1">Implicit(Double to Temperature)</a></td><td>
Implicitly converts value, represented in kelvin, to a Temperature.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_Implicit">Implicit(Temperature to Double)</a></td><td>
Implicitly converts Temperature, represented in kelvin, to a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_Inequality">Inequality</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_LessThan">LessThan</a></td><td>
Returns true if left value is less than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Returns true if left value is less or equal to than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_Modulus">Modulus</a></td><td>
Returns computed remainder after dividing first value by the second.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_Multiply">Multiply</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Temperature_op_Subtraction">Subtraction</a></td><td>
Returns computed difference of values.</td></tr></table>&nbsp;
<a href="#temperature-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_Temperature_MaxValue">MaxValue</a></td><td>
Represents the largest possible value of a Temperature. This field is constant.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_Temperature_MinValue">MinValue</a></td><td>
Represents the smallest possible value of a Temperature. This field is constant.</td></tr></table>&nbsp;
<a href="#temperature-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#temperature-structure">Back to Top</a>

## Remarks
This class behaves just like a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> representing a temperature in kelvin; it is implictly castable to and from a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> and therefore can be generally used "as" a double, but it has the advantage of handling conversions to and from other temperature representations, specifically Celsius, Fahrenheit, Newton, Rankine, Delisle, Réaumur and Rømer. 

## Examples
This example converts Celsius to Fahrenheit: 
```
public double GetFahrenheit(double celsius)
{
    return Temperature.FromCelsius(celsius).ToFahrenheit();
}
```


## See Also


#### Reference
<a href="N_GSF_Units">GSF.Units Namespace</a><br />