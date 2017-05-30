# BinaryValueBase(*TEndianOrder*) Class
 

Represents the base class for a binary data sample stored as a byte array, but implicitly castable to most common native types.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.BinaryValueBase(TEndianOrder)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_BigBinaryValue">GSF.BigBinaryValue</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_LittleBinaryValue">GSF.LittleBinaryValue</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_NativeBinaryValue">GSF.NativeBinaryValue</a><br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class BinaryValueBase<TEndianOrder>
where TEndianOrder : <a href="T_GSF_EndianOrder">EndianOrder</a>

```

**VB**<br />
``` VB
Public MustInherit Class BinaryValueBase(Of TEndianOrder As <a href="T_GSF_EndianOrder">EndianOrder</a>)
```

**C++**<br />
``` C++
generic<typename TEndianOrder>
where TEndianOrder : <a href="T_GSF_EndianOrder">EndianOrder</a>
public ref class BinaryValueBase abstract
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type BinaryValueBase<'TEndianOrder when 'TEndianOrder : <a href="T_GSF_EndianOrder">EndianOrder</a>> =  class end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TEndianOrder</dt><dd>Type of <a href="T_GSF_EndianOrder">EndianOrder</a> class used to transpose byte order of derived implementation of BinaryValueBase(TEndianOrder).</dd></dl>&nbsp;
The BinaryValueBase(TEndianOrder) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_BinaryValueBase_1__ctor">BinaryValueBase(TEndianOrder)</a></td><td>
Creates a new binary value from the given byte array.</td></tr></table>&nbsp;
<a href="#binaryvaluebase(*tendianorder*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a></td><td>
Gets or sets the binary representation of this data sample.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_BinaryValueBase_1_TypeCode">TypeCode</a></td><td>
Gets or sets <a href="P_GSF_BinaryValueBase_1_TypeCode">TypeCode</a> that this binary data sample represents.</td></tr></table>&nbsp;
<a href="#binaryvaluebase(*tendianorder*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
Returns a byte from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToDouble">ToDouble</a></td><td>
Returns a double-precision floating point number, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToInt16">ToInt16</a></td><td>
Returns a 16-bit signed integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToInt24">ToInt24</a></td><td>
Returns a 24-bit signed integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToInt32">ToInt32</a></td><td>
Returns a 32-bit signed integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToInt64">ToInt64</a></td><td>
Returns a 64-bit signed integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToSingle">ToSingle</a></td><td>
Returns a single-precision floating point number, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToUInt16">ToUInt16</a></td><td>
Returns a 16-bit unsigned integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToUInt24">ToUInt24</a></td><td>
Returns a 24-bit unsigned integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToUInt32">ToUInt32</a></td><td>
Returns a 32-bit unsigned integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_BinaryValueBase_1_ToUInt64">ToUInt64</a></td><td>
Returns a 64-bit unsigned integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.</td></tr></table>&nbsp;
<a href="#binaryvaluebase(*tendianorder*)-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_BinaryValueBase_1_s_endianOrder">s_endianOrder</a></td><td><a href="T_GSF_EndianOrder">EndianOrder</a> instance used to transpose byte order of derived implementation of BinaryValueBase(TEndianOrder).</td></tr></table>&nbsp;
<a href="#binaryvaluebase(*tendianorder*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#binaryvaluebase(*tendianorder*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />