# Angle Structure
 

Represents an angle, in radians, as a double-precision floating-point number.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public struct Angle : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Angle>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Angle>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Structure Angle
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of Angle), 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of Angle), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public value class Angle : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Angle>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Angle>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type Angle =  
    struct
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Angle>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Angle>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>>
    end
```

**JavaScript**<br />
``` JavaScript

```

The Angle type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle__ctor">Angle</a></td><td>
Creates a new Angle.</td></tr></table>&nbsp;
<a href="#angle-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_Average">Average</a></td><td>
Calculates an average of the specified sequence of Angle values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_CompareTo_1">CompareTo(Double)</a></td><td>
Compares this instance to a specified <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_CompareTo_2">CompareTo(Object)</a></td><td>
Compares this instance to a specified object and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_CompareTo">CompareTo(Angle)</a></td><td>
Compares this instance to a specified Angle and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_Equals_1">Equals(Double)</a></td><td>
Returns a value indicating whether this instance is equal to a specified <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_Equals_2">Equals(Object)</a></td><td>
Returns a value indicating whether this instance is equal to a specified object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_Equals">Equals(Angle)</a></td><td>
Returns a value indicating whether this instance is equal to a specified Angle value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_FromAngularMil">FromAngularMil</a></td><td>
Creates a new Angle value from the specified *value* in angular mil.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_FromArcMinutes">FromArcMinutes</a></td><td>
Creates a new Angle value from the specified *value* in arcminutes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_FromArcSeconds">FromArcSeconds</a></td><td>
Creates a new Angle value from the specified *value* in arcseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_FromDegrees">FromDegrees</a></td><td>
Creates a new Angle value from the specified *value* in degrees.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_FromGrads">FromGrads</a></td><td>
Creates a new Angle value from the specified *value* in grads.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_GetTypeCode">GetTypeCode</a></td><td>
Returns the <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> for value type <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_Parse">Parse(String)</a></td><td>
Converts the string representation of a number to its Angle equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_Parse_1">Parse(String, NumberStyles)</a></td><td>
Converts the string representation of a number in a specified style to its Angle equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_Parse_3">Parse(String, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified culture-specific format to its Angle equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_Parse_2">Parse(String, NumberStyles, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its Angle equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_ToAngularMil">ToAngularMil</a></td><td>
Gets the Angle value in angular mil.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_ToArcMinutes">ToArcMinutes</a></td><td>
Gets the Angle value in arcminutes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_ToArcSeconds">ToArcSeconds</a></td><td>
Gets the Angle value in arcseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_ToDegrees">ToDegrees</a></td><td>
Gets the Angle value in degrees.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_ToGrads">ToGrads</a></td><td>
Gets the Angle value in grads.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_ToRange">ToRange</a></td><td>
Gets the equivalent angle moved within the range of *minValue* and *minValue* + 2.0 * <a href="http://msdn2.microsoft.com/en-us/library/57db8sxw" target="_blank">PI</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_ToString">ToString()</a></td><td>
Converts the numeric value of this instance to its equivalent string representation.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_ToString_1">ToString(IFormatProvider)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation using the specified culture-specific format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_ToString_2">ToString(String)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation, using the specified format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_Angle_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation using the specified format and culture-specific format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_TryParse">TryParse(String, Angle)</a></td><td>
Converts the string representation of a number to its Angle equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_TryParse_1">TryParse(String, NumberStyles, IFormatProvider, Angle)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its Angle equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_Unwrap">Unwrap</a></td><td>
Unwraps a set of Angle values so a comparable mathematical operation can be applied.</td></tr></table>&nbsp;
<a href="#angle-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_Addition">Addition</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_Division">Division</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_Equality">Equality</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_Exponent">Exponent</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_GreaterThan">GreaterThan</a></td><td>
Returns true if left value is greater than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Returns true if left value is greater than or equal to right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_Implicit_1">Implicit(Double to Angle)</a></td><td>
Implicitly converts value, represented in radians, to an Angle.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_Implicit">Implicit(Angle to Double)</a></td><td>
Implicitly converts Angle, represented in radians, to a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_Inequality">Inequality</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_LessThan">LessThan</a></td><td>
Returns true if left value is less than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Returns true if left value is less or equal to than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_Modulus">Modulus</a></td><td>
Returns computed remainder after dividing first value by the second.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_Multiply">Multiply</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_Angle_op_Subtraction">Subtraction</a></td><td>
Returns computed difference of values.</td></tr></table>&nbsp;
<a href="#angle-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_Angle_MaxValue">MaxValue</a></td><td>
Represents the largest possible value of an Angle. This field is constant.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_Angle_MinValue">MinValue</a></td><td>
Represents the smallest possible value of an Angle. This field is constant.</td></tr></table>&nbsp;
<a href="#angle-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#angle-structure">Back to Top</a>

## Remarks
This class behaves just like a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> representing an angle in radians; it is implictly castable to and from a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> and therefore can be generally used "as" a double, but it has the advantage of handling conversions to and from other angle representations, specifically degrees, grads (a.k.a., grade, gradian and gon), arcminutes (a.k.a., minute of arc and MOA), arcseconds (a.k.a., second of arc) and angular mil (a.k.a. mil). 

## Examples
This example converts degrees to grads: 
```
public double GetGrads(double degrees)
{
    return Angle.FromDegrees(degrees).ToGrads();
}
```


## See Also


#### Reference
<a href="N_GSF_Units">GSF.Units Namespace</a><br />