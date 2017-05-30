# LittleBinaryValue Class
 

Represents a little-endian ordered binary data sample stored as a byte array, but implicitly castable to most common native types.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_BinaryValueBase_1">GSF.BinaryValueBase</a>(<a href="T_GSF_LittleEndianOrder">LittleEndianOrder</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.LittleBinaryValue<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class LittleBinaryValue : <a href="T_GSF_BinaryValueBase_1">BinaryValueBase</a><<a href="T_GSF_LittleEndianOrder">LittleEndianOrder</a>>
```

**VB**<br />
``` VB
Public Class LittleBinaryValue
	Inherits <a href="T_GSF_BinaryValueBase_1">BinaryValueBase</a>(Of <a href="T_GSF_LittleEndianOrder">LittleEndianOrder</a>)
```

**C++**<br />
``` C++
public ref class LittleBinaryValue : public <a href="T_GSF_BinaryValueBase_1">BinaryValueBase</a><<a href="T_GSF_LittleEndianOrder">LittleEndianOrder</a>^>
```

**F#**<br />
``` F#
type LittleBinaryValue =  
    class
        inherit <a href="T_GSF_BinaryValueBase_1">BinaryValueBase</a><<a href="T_GSF_LittleEndianOrder">LittleEndianOrder</a>>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.LittleBinaryValue = function();

Type.createClass(
	'GSF.LittleBinaryValue',
	<a href="T_GSF_BinaryValueBase_1">GSF.BinaryValueBase`1</a>);
```

The LittleBinaryValue type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_LittleBinaryValue__ctor">LittleBinaryValue(Byte[])</a></td><td>
Creates a new little-endian ordered binary value from the given byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_LittleBinaryValue__ctor_2">LittleBinaryValue(TypeCode, Byte[])</a></td><td>
Creates a new little-endian ordered binary value from the given byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_LittleBinaryValue__ctor_1">LittleBinaryValue(Byte[], Int32, Int32)</a></td><td>
Creates a new little-endian ordered binary value from the given byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_LittleBinaryValue__ctor_3">LittleBinaryValue(TypeCode, Byte[], Int32, Int32)</a></td><td>
Creates a new little-endian ordered binary value from the given byte array.</td></tr></table>&nbsp;
<a href="#littlebinaryvalue-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a></td><td>
Gets or sets the binary representation of this data sample.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_BinaryValueBase_1_TypeCode">TypeCode</a></td><td>
Gets or sets <a href="P_GSF_BinaryValueBase_1_TypeCode">TypeCode</a> that this binary data sample represents.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr></table>&nbsp;
<a href="#littlebinaryvalue-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_LittleBinaryValue_ConvertToType">ConvertToType</a></td><td>
Returns a LittleBinaryValue representation of source value converted to specified <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToByte">ToByte</a></td><td>
Returns a byte from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToDouble">ToDouble</a></td><td>
Returns a double-precision floating point number, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToInt16">ToInt16</a></td><td>
Returns a 16-bit signed integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToInt24">ToInt24</a></td><td>
Returns a 24-bit signed integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToInt32">ToInt32</a></td><td>
Returns a 32-bit signed integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToInt64">ToInt64</a></td><td>
Returns a 64-bit signed integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToSingle">ToSingle</a></td><td>
Returns a single-precision floating point number, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_LittleBinaryValue_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current LittleBinaryValue.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToUInt16">ToUInt16</a></td><td>
Returns a 16-bit unsigned integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToUInt24">ToUInt24</a></td><td>
Returns a 24-bit unsigned integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToUInt32">ToUInt32</a></td><td>
Returns a 32-bit unsigned integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToUInt64">ToUInt64</a></td><td>
Returns a 64-bit unsigned integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.
 (Inherited from <a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder)</a>.)</td></tr></table>&nbsp;
<a href="#littlebinaryvalue-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_13">Implicit(Byte to LittleBinaryValue)</a></td><td>
Implicitly converts <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> to LittleBinaryValue.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_14">Implicit(Double to LittleBinaryValue)</a></td><td>
Implicitly converts <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> to LittleBinaryValue.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_15">Implicit(Int16 to LittleBinaryValue)</a></td><td>
Implicitly converts <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a> to LittleBinaryValue.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_16">Implicit(Int32 to LittleBinaryValue)</a></td><td>
Implicitly converts <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> to LittleBinaryValue.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_17">Implicit(Int64 to LittleBinaryValue)</a></td><td>
Implicitly converts <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> to LittleBinaryValue.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_18">Implicit(Single to LittleBinaryValue)</a></td><td>
Implicitly converts <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a> to LittleBinaryValue.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_19">Implicit(UInt16 to LittleBinaryValue)</a></td><td>
Implicitly converts <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a> to LittleBinaryValue.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_20">Implicit(UInt32 to LittleBinaryValue)</a></td><td>
Implicitly converts <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a> to LittleBinaryValue.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_21">Implicit(UInt64 to LittleBinaryValue)</a></td><td>
Implicitly converts <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a> to LittleBinaryValue.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit">Implicit(Int24 to LittleBinaryValue)</a></td><td>
Implicitly converts <a href="T_GSF_Int24">Int24</a> to LittleBinaryValue.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_1">Implicit(LittleBinaryValue to Byte)</a></td><td>
Implicitly converts LittleBinaryValue to <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_2">Implicit(LittleBinaryValue to Int16)</a></td><td>
Implicitly converts LittleBinaryValue to <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_3">Implicit(LittleBinaryValue to UInt16)</a></td><td>
Implicitly converts LittleBinaryValue to <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_4">Implicit(LittleBinaryValue to Int24)</a></td><td>
Implicitly converts LittleBinaryValue to <a href="T_GSF_Int24">Int24</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_5">Implicit(LittleBinaryValue to UInt24)</a></td><td>
Implicitly converts LittleBinaryValue to <a href="T_GSF_UInt24">UInt24</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_6">Implicit(LittleBinaryValue to Int32)</a></td><td>
Implicitly converts LittleBinaryValue to <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_7">Implicit(LittleBinaryValue to UInt32)</a></td><td>
Implicitly converts LittleBinaryValue to <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_8">Implicit(LittleBinaryValue to Int64)</a></td><td>
Implicitly converts LittleBinaryValue to <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_9">Implicit(LittleBinaryValue to UInt64)</a></td><td>
Implicitly converts LittleBinaryValue to <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_10">Implicit(LittleBinaryValue to Single)</a></td><td>
Implicitly converts LittleBinaryValue to <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_11">Implicit(LittleBinaryValue to Double)</a></td><td>
Implicitly converts LittleBinaryValue to <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_LittleBinaryValue_op_Implicit_12">Implicit(UInt24 to LittleBinaryValue)</a></td><td>
Implicitly converts <a href="T_GSF_UInt24">UInt24</a> to LittleBinaryValue.</td></tr></table>&nbsp;
<a href="#littlebinaryvalue-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#littlebinaryvalue-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />