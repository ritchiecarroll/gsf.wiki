# UInt24 Structure
 

Represents a 3-byte, 24-bit unsigned integer.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public struct UInt24 : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><UInt24>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><UInt24>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a>>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Structure UInt24
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of UInt24), 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of UInt24), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public value class UInt24 : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><UInt24>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><UInt24>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a>>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type UInt24 =  
    struct
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><UInt24>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><UInt24>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a>>
    end
```

**JavaScript**<br />
``` JavaScript

```

The UInt24 type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24__ctor_2">UInt24(UInt32)</a></td><td>
Creates 24-bit unsigned integer from a 32-bit unsigned integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24__ctor">UInt24(UInt24)</a></td><td>
Creates 24-bit unsigned integer from an existing 24-bit unsigned integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24__ctor_1">UInt24(Byte[], Int32)</a></td><td>
Creates 24-bit unsigned integer from three bytes at a specified position in a byte array.</td></tr></table>&nbsp;
<a href="#uint24-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_CompareTo_1">CompareTo(Object)</a></td><td>
Compares this instance to a specified object and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_CompareTo_2">CompareTo(UInt32)</a></td><td>
Compares this instance to a specified 32-bit unsigned integer and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_CompareTo">CompareTo(UInt24)</a></td><td>
Compares this instance to a specified 24-bit unsigned integer and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_Equals_1">Equals(Object)</a></td><td>
Returns a value indicating whether this instance is equal to a specified object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_Equals_2">Equals(UInt32)</a></td><td>
Returns a value indicating whether this instance is equal to a specified uint value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_Equals">Equals(UInt24)</a></td><td>
Returns a value indicating whether this instance is equal to a specified UInt24 value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_GetBytes">GetBytes()</a></td><td>
Returns the UInt24 value as an array of three bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_GetBytes_1">GetBytes(UInt24)</a></td><td>
Returns the specified UInt24 value as an array of three bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_GetTypeCode">GetTypeCode</a></td><td>
Returns the System.TypeCode for value type System.UInt32 (there is no defined type code for an UInt24).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_GetValue">GetValue</a></td><td>
Returns a 24-bit unsigned integer from three bytes at a specified position in a byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_Parse">Parse(String)</a></td><td>
Converts the string representation of a number to its 24-bit unsigned integer equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_Parse_1">Parse(String, NumberStyles)</a></td><td>
Converts the string representation of a number in a specified style to its 24-bit unsigned integer equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_Parse_3">Parse(String, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified culture-specific format to its 24-bit unsigned integer equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_Parse_2">Parse(String, NumberStyles, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its 24-bit unsigned integer equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_ToString">ToString()</a></td><td>
Converts the numeric value of this instance to its equivalent string representation.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_ToString_1">ToString(IFormatProvider)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation using the specified culture-specific format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_ToString_2">ToString(String)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation, using the specified format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_UInt24_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation using the specified format and culture-specific format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_TryParse">TryParse(String, UInt24)</a></td><td>
Converts the string representation of a number to its 24-bit unsigned integer equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_TryParse_1">TryParse(String, NumberStyles, IFormatProvider, UInt24)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its 24-bit unsigned integer equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr></table>&nbsp;
<a href="#uint24-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Addition_2">Addition(UInt32, UInt24)</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Addition">Addition(UInt24, UInt24)</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Addition_1">Addition(UInt24, UInt32)</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_BitwiseAnd_2">BitwiseAnd(UInt32, UInt24)</a></td><td>
Returns logical bitwise AND of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_BitwiseAnd">BitwiseAnd(UInt24, UInt24)</a></td><td>
Returns logical bitwise AND of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_BitwiseAnd_1">BitwiseAnd(UInt24, UInt32)</a></td><td>
Returns logical bitwise AND of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_BitwiseOr_2">BitwiseOr(UInt32, UInt24)</a></td><td>
Returns logical bitwise OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_BitwiseOr">BitwiseOr(UInt24, UInt24)</a></td><td>
Returns logical bitwise OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_BitwiseOr_1">BitwiseOr(UInt24, UInt32)</a></td><td>
Returns logical bitwise OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Decrement">Decrement</a></td><td>
Returns decremented value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Division_2">Division(UInt32, UInt24)</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Division">Division(UInt24, UInt24)</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Division_1">Division(UInt24, UInt32)</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Equality_2">Equality(UInt32, UInt24)</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Equality">Equality(UInt24, UInt24)</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Equality_1">Equality(UInt24, UInt32)</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_ExclusiveOr_2">ExclusiveOr(UInt32, UInt24)</a></td><td>
Returns logical bitwise exclusive-OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_ExclusiveOr">ExclusiveOr(UInt24, UInt24)</a></td><td>
Returns logical bitwise exclusive-OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_ExclusiveOr_1">ExclusiveOr(UInt24, UInt32)</a></td><td>
Returns logical bitwise exclusive-OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit_5">Explicit(Decimal to UInt24)</a></td><td>
Explicitly converts value to an UInt24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit_6">Explicit(Double to UInt24)</a></td><td>
Explicitly converts value to an UInt24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit_7">Explicit(Enum to UInt24)</a></td><td>
Explicitly converts value to an UInt24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit_8">Explicit(Single to UInt24)</a></td><td>
Explicitly converts value to an UInt24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit_9">Explicit(String to UInt24)</a></td><td>
Explicitly converts value to an UInt24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit_10">Explicit(UInt32 to UInt24)</a></td><td>
Explicitly converts value to an UInt24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit_11">Explicit(UInt64 to UInt24)</a></td><td>
Explicitly converts value to an UInt24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit">Explicit(Int24 to UInt24)</a></td><td>
Explicitly converts value to an UInt24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit_1">Explicit(UInt24 to Int24)</a></td><td>
Explicitly converts value to an <a href="T_GSF_Int24">Int24</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit_2">Explicit(UInt24 to Int16)</a></td><td>
Explicitly converts UInt24 to <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit_3">Explicit(UInt24 to UInt16)</a></td><td>
Explicitly converts UInt24 to <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Explicit_4">Explicit(UInt24 to Byte)</a></td><td>
Explicitly converts UInt24 to <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Exponent_2">Exponent(Int32, UInt24)</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Exponent">Exponent(UInt24, UInt24)</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Exponent_1">Exponent(UInt24, Int32)</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_False">False</a></td><td>
Returns true if value is equal to zero.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_GreaterThan_2">GreaterThan(UInt32, UInt24)</a></td><td>
Returns true if left value is greater than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_GreaterThan">GreaterThan(UInt24, UInt24)</a></td><td>
Returns true if left value is greater than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_GreaterThan_1">GreaterThan(UInt24, UInt32)</a></td><td>
Returns true if left value is greater than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_GreaterThanOrEqual_2">GreaterThanOrEqual(UInt32, UInt24)</a></td><td>
Returns true if left value is greater than or equal to right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_GreaterThanOrEqual">GreaterThanOrEqual(UInt24, UInt24)</a></td><td>
Returns true if left value is greater than or equal to right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_GreaterThanOrEqual_1">GreaterThanOrEqual(UInt24, UInt32)</a></td><td>
Returns true if left value is greater than or equal to right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Implicit_8">Implicit(Byte to UInt24)</a></td><td>
Implicitly converts value to an UInt24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Implicit_9">Implicit(Char to UInt24)</a></td><td>
Implicitly converts value to an UInt24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Implicit_10">Implicit(UInt16 to UInt24)</a></td><td>
Implicitly converts value to an UInt24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Implicit">Implicit(UInt24 to Int32)</a></td><td>
Implicitly converts UInt24 to <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Implicit_1">Implicit(UInt24 to UInt32)</a></td><td>
Implicitly converts UInt24 to <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Implicit_2">Implicit(UInt24 to Int64)</a></td><td>
Implicitly converts UInt24 to <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Implicit_3">Implicit(UInt24 to UInt64)</a></td><td>
Implicitly converts UInt24 to <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Implicit_4">Implicit(UInt24 to Double)</a></td><td>
Implicitly converts UInt24 to <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Implicit_5">Implicit(UInt24 to Single)</a></td><td>
Implicitly converts UInt24 to <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Implicit_6">Implicit(UInt24 to Decimal)</a></td><td>
Implicitly converts UInt24 to <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Implicit_7">Implicit(UInt24 to String)</a></td><td>
Implicitly converts UInt24 to <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Increment">Increment</a></td><td>
Returns incremented value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Inequality_2">Inequality(UInt32, UInt24)</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Inequality">Inequality(UInt24, UInt24)</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Inequality_1">Inequality(UInt24, UInt32)</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_LeftShift">LeftShift</a></td><td>
Returns value after left shifts of first value by the number of bits specified by second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_LessThan_2">LessThan(UInt32, UInt24)</a></td><td>
Returns true if left value is less than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_LessThan">LessThan(UInt24, UInt24)</a></td><td>
Returns true if left value is less than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_LessThan_1">LessThan(UInt24, UInt32)</a></td><td>
Returns true if left value is less than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_LessThanOrEqual_2">LessThanOrEqual(UInt32, UInt24)</a></td><td>
Returns true if left value is less or equal to than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_LessThanOrEqual">LessThanOrEqual(UInt24, UInt24)</a></td><td>
Returns true if left value is less or equal to than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_LessThanOrEqual_1">LessThanOrEqual(UInt24, UInt32)</a></td><td>
Returns true if left value is less or equal to than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Modulus_2">Modulus(UInt32, UInt24)</a></td><td>
Returns computed remainder after dividing first value by the second.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Modulus">Modulus(UInt24, UInt24)</a></td><td>
Returns computed remainder after dividing first value by the second.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Modulus_1">Modulus(UInt24, UInt32)</a></td><td>
Returns computed remainder after dividing first value by the second.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Multiply_2">Multiply(UInt32, UInt24)</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Multiply">Multiply(UInt24, UInt24)</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Multiply_1">Multiply(UInt24, UInt32)</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_OnesComplement">OnesComplement</a></td><td>
Returns bitwise complement of value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_RightShift">RightShift</a></td><td>
Returns value after right shifts of first value by the number of bits specified by second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Subtraction_2">Subtraction(UInt32, UInt24)</a></td><td>
Returns computed difference of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Subtraction">Subtraction(UInt24, UInt24)</a></td><td>
Returns computed difference of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_Subtraction_1">Subtraction(UInt24, UInt32)</a></td><td>
Returns computed difference of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_UInt24_op_True">True</a></td><td>
Returns true if value is greater than zero.</td></tr></table>&nbsp;
<a href="#uint24-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_UInt24_BitMask">BitMask</a></td><td>
High byte bit-mask used when a 24-bit integer is stored within a 32-bit integer. This field is constant.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_UInt24_MaxValue">MaxValue</a></td><td>
Represents the largest possible value of an Int24. This field is constant.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_UInt24_MinValue">MinValue</a></td><td>
Represents the smallest possible value of an Int24. This field is constant.</td></tr></table>&nbsp;
<a href="#uint24-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_BitRotL_1">BitRotL</a></td><td>
Performs rightwise bit-rotation for the specified number of rotations.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_BitRotR_1">BitRotR</a></td><td>
Performs rightwise bit-rotation for the specified number of rotations.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_CheckBits_4">CheckBits(Bits)</a></td><td>Overloaded.  
Determines if specified *bits* are set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_CheckBits_6">CheckBits(UInt24)</a></td><td>Overloaded.  
Determines if specified *bits* are set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_CheckBits_5">CheckBits(Bits, Boolean)</a></td><td>Overloaded.  
Determines if specified *bits* are set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_CheckBits_7">CheckBits(UInt24, Boolean)</a></td><td>Overloaded.  
Determines if specified *bits* are set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_ClearBits_2">ClearBits(Bits)</a></td><td>Overloaded.  
Returns value with specified *bits* cleared.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_ClearBits_3">ClearBits(UInt24)</a></td><td>Overloaded.  
Returns value with specified *bits* cleared.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_GetMaskedValue_2">GetMaskedValue(Bits)</a></td><td>Overloaded.  
Returns value stored in the bits represented by the specified *bitmask*.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_GetMaskedValue_3">GetMaskedValue(UInt24)</a></td><td>Overloaded.  
Returns value stored in the bits represented by the specified *bitmask*.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_SetBits_2">SetBits(Bits)</a></td><td>Overloaded.  
Returns value with specified *bits* set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_SetBits_3">SetBits(UInt24)</a></td><td>Overloaded.  
Returns value with specified *bits* set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_SetMaskedValue_2">SetMaskedValue(Bits, UInt24)</a></td><td>Overloaded.  
Returns value after setting a new *value* for the bits specified by the *bitmask*.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_SetMaskedValue_3">SetMaskedValue(UInt24, UInt24)</a></td><td>Overloaded.  
Returns value after setting a new *value* for the bits specified by the *bitmask*.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_ToggleBits_2">ToggleBits(Bits)</a></td><td>Overloaded.  
Returns value with specified *bits* toggled.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_ToggleBits_3">ToggleBits(UInt24)</a></td><td>Overloaded.  
Returns value with specified *bits* toggled.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr></table>&nbsp;
<a href="#uint24-structure">Back to Top</a>

## Remarks

This class behaves like most other intrinsic unsigned integers but allows a 3-byte, 24-bit integer implementation that is often found in many digital-signal processing arenas and different kinds of protocol parsing. An unsigned 24-bit integer is typically used to save storage space on disk where its value range of 0 to 16777215 is sufficient, but the unsigned Int16 value range of 0 to 65535 is too small.

This structure uses an UInt32 internally for storage and most other common expected integer functionality, so using a 24-bit integer will not save memory. However, if the 24-bit unsigned integer range (0 to 16777215) suits your data needs you can save disk space by only storing the three bytes that this integer actually consumes. You can do this by calling the UInt24.GetBytes function to return a three byte binary array that can be serialized to the desired destination and then calling the UInt24.GetValue function to restore the UInt24 value from those three bytes.

All the standard operators for the UInt24 have been fully defined for use with both UInt24 and UInt32 unsigned integers; you should find that without the exception UInt24 can be compared and numerically calculated with an UInt24 or UInt32. Necessary casting should be minimal and typical use should be very simple - just as if you are using any other native unsigned integer.


## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />