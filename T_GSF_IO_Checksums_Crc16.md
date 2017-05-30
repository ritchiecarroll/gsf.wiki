# Crc16 Class
 

Generates a byte-wise 16-bit CRC calculation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.Checksums.Crc16<br />
**Namespace:**&nbsp;<a href="N_GSF_IO_Checksums">GSF.IO.Checksums</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public sealed class Crc16
```

**VB**<br />
``` VB
Public NotInheritable Class Crc16
```

**C++**<br />
``` C++
public ref class Crc16 sealed
```

**F#**<br />
``` F#
[<SealedAttribute>]
type Crc16 =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.Checksums.Crc16 = function();

Type.createClass(
	'GSF.IO.Checksums.Crc16');
```

The Crc16 type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Checksums_Crc16__ctor">Crc16()</a></td><td>
Creates a new instance of the Crc16 class. The checksum starts off with a value of 0x0000.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Checksums_Crc16__ctor_1">Crc16(ChecksumType)</a></td><td>
Creates a new instance of the Crc16 class.</td></tr></table>&nbsp;
<a href="#crc16-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_Checksums_Crc16_Value">Value</a></td><td>
Returns the CRC-16 data checksum computed so far.</td></tr></table>&nbsp;
<a href="#crc16-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Checksums_Crc16_Reset">Reset()</a></td><td>
Resets the CRC-16 data checksum as if no update was ever called.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Checksums_Crc16_Reset_1">Reset(ChecksumType)</a></td><td>
Resets the CRC-16 data checksum as if no update was ever called.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Checksums_Crc16_Update">Update(Byte)</a></td><td>
Updates the checksum with the byte value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Checksums_Crc16_Update_1">Update(Byte[])</a></td><td>
Updates the checksum with the bytes taken from the array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Checksums_Crc16_Update_2">Update(Byte[], Int32, Int32)</a></td><td>
Adds the byte array to the data checksum.</td></tr></table>&nbsp;
<a href="#crc16-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#crc16-class">Back to Top</a>

## Remarks

2-byte (16-bit) CRC: The generating polynomial is

16 15 2 1

G(X) = X + X + X + X


## See Also


#### Reference
<a href="N_GSF_IO_Checksums">GSF.IO.Checksums Namespace</a><br />