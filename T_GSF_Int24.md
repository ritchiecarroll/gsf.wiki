# Int24 Structure
 

Represents a 3-byte, 24-bit signed integer.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public struct Int24 : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Int24>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Int24>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Structure Int24
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of Int24), 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of Int24), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public value class Int24 : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Int24>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Int24>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type Int24 =  
    struct
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Int24>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Int24>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>
    end
```

**JavaScript**<br />
``` JavaScript

```

The Int24 type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24__ctor_2">Int24(Int32)</a></td><td>
Creates 24-bit signed integer from a 32-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24__ctor">Int24(Int24)</a></td><td>
Creates 24-bit signed integer from an existing 24-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24__ctor_1">Int24(Byte[], Int32)</a></td><td>
Creates 24-bit signed integer from three bytes at a specified position in a byte array.</td></tr></table>&nbsp;
<a href="#int24-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_CompareTo_1">CompareTo(Int32)</a></td><td>
Compares this instance to a specified 32-bit signed integer and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_CompareTo_2">CompareTo(Object)</a></td><td>
Compares this instance to a specified object and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_CompareTo">CompareTo(Int24)</a></td><td>
Compares this instance to a specified 24-bit signed integer and returns an indication of their relative values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_Equals_1">Equals(Int32)</a></td><td>
Returns a value indicating whether this instance is equal to a specified Int32 value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_Equals_2">Equals(Object)</a></td><td>
Returns a value indicating whether this instance is equal to a specified object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_Equals">Equals(Int24)</a></td><td>
Returns a value indicating whether this instance is equal to a specified Int24 value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_GetBytes">GetBytes()</a></td><td>
Returns the Int24 value as an array of three bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_GetBytes_1">GetBytes(Int24)</a></td><td>
Returns the specified Int24 value as an array of three bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_GetTypeCode">GetTypeCode</a></td><td>
Returns the System.TypeCode for value type System.Int32 (there is no defined type code for an Int24).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_GetValue">GetValue</a></td><td>
Returns a 24-bit signed integer from three bytes at a specified position in a byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_Parse">Parse(String)</a></td><td>
Converts the string representation of a number to its 24-bit signed integer equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_Parse_1">Parse(String, NumberStyles)</a></td><td>
Converts the string representation of a number in a specified style to its 24-bit signed integer equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_Parse_3">Parse(String, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified culture-specific format to its 24-bit signed integer equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_Parse_2">Parse(String, NumberStyles, IFormatProvider)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its 24-bit signed integer equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_ToString">ToString()</a></td><td>
Converts the numeric value of this instance to its equivalent string representation.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_ToString_1">ToString(IFormatProvider)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation using the specified culture-specific format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_ToString_2">ToString(String)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation, using the specified format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Int24_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Converts the numeric value of this instance to its equivalent string representation using the specified format and culture-specific format information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_TryParse">TryParse(String, Int24)</a></td><td>
Converts the string representation of a number to its 24-bit signed integer equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_TryParse_1">TryParse(String, NumberStyles, IFormatProvider, Int24)</a></td><td>
Converts the string representation of a number in a specified style and culture-specific format to its 24-bit signed integer equivalent. A return value indicates whether the conversion succeeded or failed.</td></tr></table>&nbsp;
<a href="#int24-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Addition_2">Addition(Int32, Int24)</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Addition">Addition(Int24, Int24)</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Addition_1">Addition(Int24, Int32)</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_BitwiseAnd_2">BitwiseAnd(Int32, Int24)</a></td><td>
Returns logical bitwise AND of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_BitwiseAnd">BitwiseAnd(Int24, Int24)</a></td><td>
Returns logical bitwise AND of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_BitwiseAnd_1">BitwiseAnd(Int24, Int32)</a></td><td>
Returns logical bitwise AND of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_BitwiseOr_2">BitwiseOr(Int32, Int24)</a></td><td>
Returns logical bitwise OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_BitwiseOr">BitwiseOr(Int24, Int24)</a></td><td>
Returns logical bitwise OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_BitwiseOr_1">BitwiseOr(Int24, Int32)</a></td><td>
Returns logical bitwise OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Decrement">Decrement</a></td><td>
Returns decremented value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Division_2">Division(Int32, Int24)</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Division">Division(Int24, Int24)</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Division_1">Division(Int24, Int32)</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Equality_2">Equality(Int32, Int24)</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Equality">Equality(Int24, Int24)</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Equality_1">Equality(Int24, Int32)</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_ExclusiveOr_2">ExclusiveOr(Int32, Int24)</a></td><td>
Returns logical bitwise exclusive-OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_ExclusiveOr">ExclusiveOr(Int24, Int24)</a></td><td>
Returns logical bitwise exclusive-OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_ExclusiveOr_1">ExclusiveOr(Int24, Int32)</a></td><td>
Returns logical bitwise exclusive-OR of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Explicit_3">Explicit(Decimal to Int24)</a></td><td>
Explicitly converts value to an Int24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Explicit_4">Explicit(Double to Int24)</a></td><td>
Explicitly converts value to an Int24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Explicit_5">Explicit(Enum to Int24)</a></td><td>
Explicitly converts value to an Int24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Explicit_6">Explicit(Int32 to Int24)</a></td><td>
Explicitly converts value to an Int24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Explicit_7">Explicit(Int64 to Int24)</a></td><td>
Explicitly converts value to an Int24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Explicit_8">Explicit(Single to Int24)</a></td><td>
Explicitly converts value to an Int24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Explicit_9">Explicit(String to Int24)</a></td><td>
Explicitly converts value to an Int24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Explicit">Explicit(Int24 to Int16)</a></td><td>
Explicitly converts Int24 to <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Explicit_1">Explicit(Int24 to UInt16)</a></td><td>
Explicitly converts Int24 to <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Explicit_2">Explicit(Int24 to Byte)</a></td><td>
Explicitly converts Int24 to <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Exponent_2">Exponent(Int32, Int24)</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Exponent">Exponent(Int24, Int24)</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Exponent_1">Exponent(Int24, Int32)</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_False">False</a></td><td>
Returns true if value is equal to zero.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_GreaterThan_2">GreaterThan(Int32, Int24)</a></td><td>
Returns true if left value is greater than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_GreaterThan">GreaterThan(Int24, Int24)</a></td><td>
Returns true if left value is greater than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_GreaterThan_1">GreaterThan(Int24, Int32)</a></td><td>
Returns true if left value is greater than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_GreaterThanOrEqual_2">GreaterThanOrEqual(Int32, Int24)</a></td><td>
Returns true if left value is greater than or equal to right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_GreaterThanOrEqual">GreaterThanOrEqual(Int24, Int24)</a></td><td>
Returns true if left value is greater than or equal to right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_GreaterThanOrEqual_1">GreaterThanOrEqual(Int24, Int32)</a></td><td>
Returns true if left value is greater than or equal to right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Implicit_8">Implicit(Byte to Int24)</a></td><td>
Implicitly converts value to an Int24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Implicit_9">Implicit(Char to Int24)</a></td><td>
Implicitly converts value to an Int24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Implicit_10">Implicit(Int16 to Int24)</a></td><td>
Implicitly converts value to an Int24.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Implicit">Implicit(Int24 to Int32)</a></td><td>
Implicitly converts Int24 to <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Implicit_1">Implicit(Int24 to UInt32)</a></td><td>
Implicitly converts Int24 to <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Implicit_2">Implicit(Int24 to Int64)</a></td><td>
Implicitly converts Int24 to <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Implicit_3">Implicit(Int24 to UInt64)</a></td><td>
Implicitly converts Int24 to <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Implicit_4">Implicit(Int24 to Double)</a></td><td>
Implicitly converts Int24 to <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Implicit_5">Implicit(Int24 to Single)</a></td><td>
Implicitly converts Int24 to <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Implicit_6">Implicit(Int24 to Decimal)</a></td><td>
Implicitly converts Int24 to <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Implicit_7">Implicit(Int24 to String)</a></td><td>
Implicitly converts Int24 to <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Increment">Increment</a></td><td>
Returns incremented value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Inequality_2">Inequality(Int32, Int24)</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Inequality">Inequality(Int24, Int24)</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Inequality_1">Inequality(Int24, Int32)</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_LeftShift">LeftShift</a></td><td>
Returns value after left shifts of first value by the number of bits specified by second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_LessThan_2">LessThan(Int32, Int24)</a></td><td>
Returns true if left value is less than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_LessThan">LessThan(Int24, Int24)</a></td><td>
Returns true if left value is less than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_LessThan_1">LessThan(Int24, Int32)</a></td><td>
Returns true if left value is less than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_LessThanOrEqual_2">LessThanOrEqual(Int32, Int24)</a></td><td>
Returns true if left value is less or equal to than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_LessThanOrEqual">LessThanOrEqual(Int24, Int24)</a></td><td>
Returns true if left value is less or equal to than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_LessThanOrEqual_1">LessThanOrEqual(Int24, Int32)</a></td><td>
Returns true if left value is less or equal to than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Modulus_2">Modulus(Int32, Int24)</a></td><td>
Returns computed remainder after dividing first value by the second.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Modulus">Modulus(Int24, Int24)</a></td><td>
Returns computed remainder after dividing first value by the second.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Modulus_1">Modulus(Int24, Int32)</a></td><td>
Returns computed remainder after dividing first value by the second.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Multiply_2">Multiply(Int32, Int24)</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Multiply">Multiply(Int24, Int24)</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Multiply_1">Multiply(Int24, Int32)</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_OnesComplement">OnesComplement</a></td><td>
Returns bitwise complement of value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_RightShift">RightShift</a></td><td>
Returns value after right shifts of first value by the number of bits specified by second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Subtraction_2">Subtraction(Int32, Int24)</a></td><td>
Returns computed difference of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Subtraction">Subtraction(Int24, Int24)</a></td><td>
Returns computed difference of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_Subtraction_1">Subtraction(Int24, Int32)</a></td><td>
Returns computed difference of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Int24_op_True">True</a></td><td>
Returns true if value is not zero.</td></tr></table>&nbsp;
<a href="#int24-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Int24_BitMask">BitMask</a></td><td>
High byte bit-mask used when a 24-bit integer is stored within a 32-bit integer. This field is constant.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Int24_MaxValue">MaxValue</a></td><td>
Represents the largest possible value of an Int24. This field is constant.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Int24_MinValue">MinValue</a></td><td>
Represents the smallest possible value of an Int24. This field is constant.</td></tr></table>&nbsp;
<a href="#int24-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_BitRotL">BitRotL</a></td><td>
Performs rightwise bit-rotation for the specified number of rotations.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_BitRotR">BitRotR</a></td><td>
Performs rightwise bit-rotation for the specified number of rotations.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_CheckBits">CheckBits(Bits)</a></td><td>Overloaded.  
Determines if specified *bits* are set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_CheckBits_2">CheckBits(Int24)</a></td><td>Overloaded.  
Determines if specified *bits* are set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_CheckBits_1">CheckBits(Bits, Boolean)</a></td><td>Overloaded.  
Determines if specified *bits* are set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_CheckBits_3">CheckBits(Int24, Boolean)</a></td><td>Overloaded.  
Determines if specified *bits* are set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_ClearBits">ClearBits(Bits)</a></td><td>Overloaded.  
Returns value with specified *bits* cleared.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_ClearBits_1">ClearBits(Int24)</a></td><td>Overloaded.  
Returns value with specified *bits* cleared.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_GetMaskedValue">GetMaskedValue(Bits)</a></td><td>Overloaded.  
Returns value stored in the bits represented by the specified *bitmask*.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_GetMaskedValue_1">GetMaskedValue(Int24)</a></td><td>Overloaded.  
Returns value stored in the bits represented by the specified *bitmask*.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_SetBits">SetBits(Bits)</a></td><td>Overloaded.  
Returns value with specified *bits* set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_SetBits_1">SetBits(Int24)</a></td><td>Overloaded.  
Returns value with specified *bits* set.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_SetMaskedValue">SetMaskedValue(Bits, Int24)</a></td><td>Overloaded.  
Returns value after setting a new *value* for the bits specified by the *bitmask*.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_SetMaskedValue_1">SetMaskedValue(Int24, Int24)</a></td><td>Overloaded.  
Returns value after setting a new *value* for the bits specified by the *bitmask*.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_ToggleBits">ToggleBits(Bits)</a></td><td>Overloaded.  
Returns value with specified *bits* toggled.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_BitExtensions_ToggleBits_1">ToggleBits(Int24)</a></td><td>Overloaded.  
Returns value with specified *bits* toggled.
 (Defined by <a href="T_GSF_BitExtensions">BitExtensions</a>.)</td></tr></table>&nbsp;
<a href="#int24-structure">Back to Top</a>

## Remarks

This class behaves like most other intrinsic signed integers but allows a 3-byte, 24-bit integer implementation that is often found in many digital-signal processing arenas and different kinds of protocol parsing. A signed 24-bit integer is typically used to save storage space on disk where its value range of -8388608 to 8388607 is sufficient, but the signed Int16 value range of -32768 to 32767 is too small.

This structure uses an Int32 internally for storage and most other common expected integer functionality, so using a 24-bit integer will not save memory. However, if the 24-bit signed integer range (-8388608 to 8388607) suits your data needs you can save disk space by only storing the three bytes that this integer actually consumes. You can do this by calling the Int24.GetBytes function to return a three byte binary array that can be serialized to the desired destination and then calling the Int24.GetValue function to restore the Int24 value from those three bytes.

All the standard operators for the Int24 have been fully defined for use with both Int24 and Int32 signed integers; you should find that without the exception Int24 can be compared and numerically calculated with an Int24 or Int32. Necessary casting should be minimal and typical use should be very simple - just as if you are using any other native signed integer.


## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />