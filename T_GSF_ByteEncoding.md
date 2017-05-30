# ByteEncoding Class
 

Defines a set of methods used to convert byte buffers to and from user presentable data formats.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ByteEncoding<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ByteEncoding_ASCIIEncoding">GSF.ByteEncoding.ASCIIEncoding</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ByteEncoding_Base64Encoding">GSF.ByteEncoding.Base64Encoding</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ByteEncoding_BinaryEncoding">GSF.ByteEncoding.BinaryEncoding</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ByteEncoding_DecimalEncoding">GSF.ByteEncoding.DecimalEncoding</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ByteEncoding_HexadecimalEncoding">GSF.ByteEncoding.HexadecimalEncoding</a><br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class ByteEncoding
```

**VB**<br />
``` VB
Public MustInherit Class ByteEncoding
```

**C++**<br />
``` C++
public ref class ByteEncoding abstract
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ByteEncoding =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.ByteEncoding = function();

Type.createClass(
	'GSF.ByteEncoding');
```

The ByteEncoding type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ByteEncoding__ctor">ByteEncoding</a></td><td>
Initializes a new instance of the ByteEncoding class</td></tr></table>&nbsp;
<a href="#byteencoding-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_ByteEncoding_ASCII">ASCII</a></td><td>
Handles encoding and decoding of a byte buffer into an ASCII character presentation format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_ByteEncoding_Base64">Base64</a></td><td>
Handles encoding and decoding of a byte buffer into a base64 presentation format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_ByteEncoding_BigEndianBinary">BigEndianBinary</a></td><td>
Handles encoding and decoding of a byte buffer into a big-endian binary (i.e., 0 and 1's) based presentation format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_ByteEncoding_Decimal">Decimal</a></td><td>
Handles encoding and decoding of a byte buffer into an integer-based presentation format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_ByteEncoding_Hexadecimal">Hexadecimal</a></td><td>
Handles encoding and decoding of a byte buffer into a hexadecimal-based presentation format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_ByteEncoding_LittleEndianBinary">LittleEndianBinary</a></td><td>
Handles encoding and decoding of a byte buffer into a little-endian binary (i.e., 0 and 1's) based presentation format.</td></tr></table>&nbsp;
<a href="#byteencoding-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ByteEncoding_GetBytes">GetBytes(String)</a></td><td>
Decodes given string back into a byte buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ByteEncoding_GetBytes_1">GetBytes(String, Char)</a></td><td>
Decodes given string back into a byte buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ByteEncoding_GetString">GetString(Byte[])</a></td><td>
Encodes given buffer into a user presentable representation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ByteEncoding_GetString_1">GetString(Byte[], Char)</a></td><td>
Encodes given buffer into a user presentable representation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ByteEncoding_GetString_2">GetString(Byte[], Int32, Int32)</a></td><td>
Encodes given buffer into a user presentable representation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ByteEncoding_GetString_3">GetString(Byte[], Int32, Int32, Char)</a></td><td>
Encodes given buffer into a user presentable representation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#byteencoding-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ByteEncoding_NoSpacing">NoSpacing</a></td><td>
Constant used to specify that "no spacing" should be used for data conversion.</td></tr></table>&nbsp;
<a href="#byteencoding-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#byteencoding-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />