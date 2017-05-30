# NativeEndianOrder Class
 

Represents a native-endian byte order interoperability class.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_EndianOrder">GSF.EndianOrder</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.NativeEndianOrder<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class NativeEndianOrder : <a href="T_GSF_EndianOrder">EndianOrder</a>
```

**VB**<br />
``` VB
Public Class NativeEndianOrder
	Inherits <a href="T_GSF_EndianOrder">EndianOrder</a>
```

**C++**<br />
``` C++
public ref class NativeEndianOrder : public <a href="T_GSF_EndianOrder">EndianOrder</a>
```

**F#**<br />
``` F#
type NativeEndianOrder =  
    class
        inherit <a href="T_GSF_EndianOrder">EndianOrder</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.NativeEndianOrder = function();

Type.createClass(
	'GSF.NativeEndianOrder',
	<a href="T_GSF_EndianOrder">GSF.EndianOrder</a>);
```

The NativeEndianOrder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NativeEndianOrder__ctor">NativeEndianOrder</a></td><td>
Constructs a new instance of the NativeEndianOrder class.</td></tr></table>&nbsp;
<a href="#nativeendianorder-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_NativeEndianOrder_Default">Default</a></td><td>
Returns the default instance of the NativeEndianOrder class.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EndianOrder_TargetEndianness">TargetEndianness</a></td><td>
Returns the target endian-order of this <a href="T_GSF_EndianOrder">EndianOrder</a> representation.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr></table>&nbsp;
<a href="#nativeendianorder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CoerceByteOrder">CoerceByteOrder</a></td><td> **Obsolete. **
Changes the order of a buffer (reverse or pass-through) based on the target endian-order of this <a href="T_GSF_EndianOrder">EndianOrder</a> representation.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBuffer">CopyBuffer</a></td><td> **Obsolete. **
Copies a buffer in the target endian-order of this <a href="T_GSF_EndianOrder">EndianOrder</a> representation.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_2">CopyBytes(Boolean, Byte[], Int32)</a></td><td>
Copies the specified <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> value as an array of 1 byte in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_3">CopyBytes(Char, Byte[], Int32)</a></td><td>
Copies the specified Unicode character value as an array of 2 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_4">CopyBytes(Double, Byte[], Int32)</a></td><td>
Copies the specified double-precision floating point value as an array of 8 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_5">CopyBytes(Guid, Byte[], Int32)</a></td><td> **Obsolete. **
Copies the specified <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> value as an array of 16 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_6">CopyBytes(Int16, Byte[], Int32)</a></td><td>
Copies the specified 16-bit signed integer value as an array of 2 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_7">CopyBytes(Int32, Byte[], Int32)</a></td><td>
Copies the specified 32-bit signed integer value as an array of 4 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_8">CopyBytes(Int64, Byte[], Int32)</a></td><td>
Copies the specified 64-bit signed integer value as an array of 8 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_9">CopyBytes(Single, Byte[], Int32)</a></td><td>
Copies the specified single-precision floating point value as an array of 4 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_10">CopyBytes(UInt16, Byte[], Int32)</a></td><td>
Copies the specified 16-bit unsigned integer value as an array of 2 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_11">CopyBytes(UInt32, Byte[], Int32)</a></td><td>
Copies the specified 32-bit unsigned integer value as an array of 4 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_12">CopyBytes(UInt64, Byte[], Int32)</a></td><td>
Copies the specified 64-bit unsigned integer value as an array of 8 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes">CopyBytes(Int24, Byte[], Int32)</a></td><td>
Copies the specified 24-bit signed integer value as an array of 3 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes_1">CopyBytes(UInt24, Byte[], Int32)</a></td><td>
Copies the specified 24-bit unsigned integer value as an array of 3 bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_CopyBytes__1">CopyBytes(T)(T, Byte[], Int32)</a></td><td>
Copies the specified primitive type value as an array of bytes in the target endian-order to the destination array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_2">GetBytes(Boolean)</a></td><td>
Returns the specified <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> value as an array of bytes in the target endian-order.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_3">GetBytes(Char)</a></td><td>
Returns the specified Unicode character value as an array of bytes in the target endian-order.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_4">GetBytes(Double)</a></td><td>
Returns the specified double-precision floating point value as an array of bytes in the target endian-order.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_5">GetBytes(Guid)</a></td><td> **Obsolete. **
Returns the specified <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> value as an array of bytes.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_6">GetBytes(Int16)</a></td><td>
Returns the specified 16-bit signed integer value as an array of bytes.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_7">GetBytes(Int32)</a></td><td>
Returns the specified 32-bit signed integer value as an array of bytes.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_8">GetBytes(Int64)</a></td><td>
Returns the specified 64-bit signed integer value as an array of bytes.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_9">GetBytes(Single)</a></td><td>
Returns the specified single-precision floating point value as an array of bytes in the target endian-order.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_10">GetBytes(UInt16)</a></td><td>
Returns the specified 16-bit unsigned integer value as an array of bytes.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_11">GetBytes(UInt32)</a></td><td>
Returns the specified 32-bit unsigned integer value as an array of bytes.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_12">GetBytes(UInt64)</a></td><td>
Returns the specified 64-bit unsigned integer value as an array of bytes.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes">GetBytes(Int24)</a></td><td>
Returns the specified 24-bit signed integer value as an array of bytes.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes_1">GetBytes(UInt24)</a></td><td>
Returns the specified 24-bit unsigned integer value as an array of bytes.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_GetBytes__1">GetBytes(T)(T)</a></td><td>
Returns the specified value as an array of bytes in the target endian-order.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToBoolean">ToBoolean</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> value converted from one byte at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToChar">ToChar</a></td><td>
Returns a Unicode character converted from two bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToDouble">ToDouble</a></td><td>
Returns a double-precision floating point number converted from eight bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToGuid">ToGuid</a></td><td> **Obsolete. **
Returns a <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> converted from sixteen bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToInt16">ToInt16</a></td><td>
Returns a 16-bit signed integer converted from two bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToInt24">ToInt24</a></td><td>
Returns a 24-bit signed integer converted from three bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToInt32">ToInt32</a></td><td>
Returns a 32-bit signed integer converted from four bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToInt64">ToInt64</a></td><td>
Returns a 64-bit signed integer converted from eight bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToSingle">ToSingle</a></td><td>
Returns a single-precision floating point number converted from four bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToUInt16">ToUInt16</a></td><td>
Returns a 16-bit unsigned integer converted from two bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToUInt24">ToUInt24</a></td><td>
Returns a 24-bit unsigned integer converted from three bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToUInt32">ToUInt32</a></td><td>
Returns a 32-bit unsigned integer converted from four bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EndianOrder_ToUInt64">ToUInt64</a></td><td>
Returns a 64-bit unsigned integer converted from eight bytes, accounting for target endian-order, at a specified position in a byte array.
 (Inherited from <a href="T_GSF_EndianOrder">EndianOrder</a>.)</td></tr></table>&nbsp;
<a href="#nativeendianorder-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#nativeendianorder-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />