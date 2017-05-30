# GuidExtensions Class
 

Extension methods for <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.GuidExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class GuidExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class GuidExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class GuidExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type GuidExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.GuidExtensions = function();

Type.createClass(
	'GSF.GuidExtensions');
```

The GuidExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions___ToBigEndianOrderBytes">__ToBigEndianOrderBytes(Guid)</a></td><td> **Obsolete. **
Mimicks the encoding that was present in BigEndianOrder.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions___ToBigEndianOrderBytes_1">__ToBigEndianOrderBytes(Guid, Byte[], Int32)</a></td><td> **Obsolete. **
Mimicks the encoding that was present in BigEndianOrder.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions___ToBigEndianOrderGuid">__ToBigEndianOrderGuid(Byte[])</a></td><td> **Obsolete. **
Mimicks the encoding that was present in BigEndianOrder.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions___ToBigEndianOrderGuid_1">__ToBigEndianOrderGuid(Byte[], Int32)</a></td><td> **Obsolete. **
Mimicks the encoding that was present in BigEndianOrder.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_CopyLittleEndianBytes">CopyLittleEndianBytes(Guid, Byte*)</a></td><td>
Writes a Guid in Little Endian byte order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_CopyLittleEndianBytes_1">CopyLittleEndianBytes(Guid, Byte[], Int32)</a></td><td>
Writes a Guid in Little Endian byte order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_ToLittleEndianBytes">ToLittleEndianBytes</a></td><td>
Gets the little endian encoded bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_ToLittleEndianGuid">ToLittleEndianGuid(Byte*)</a></td><td>
Reads a Guid in Little Endian byte order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_ToLittleEndianGuid_1">ToLittleEndianGuid(Byte[])</a></td><td>
Reads a Guid in Little Endian byte order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_ToLittleEndianGuid_2">ToLittleEndianGuid(Byte[], Int32)</a></td><td>
Mimicks the encoding that was present in LittleEndianOrder on a Little Endian CPU.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_ToRfcBytes">ToRfcBytes(Guid)</a></td><td>
Encodes a <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> following RFC 4122.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_ToRfcBytes_1">ToRfcBytes(Guid, Byte*)</a></td><td>
Encodes a <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> following RFC 4122.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_ToRfcBytes_2">ToRfcBytes(Guid, Byte[], Int32)</a></td><td>
Encodes a <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> following RFC 4122.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_ToRfcGuid">ToRfcGuid(Byte*)</a></td><td>
Decodes a <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> following RFC 4122</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_ToRfcGuid_1">ToRfcGuid(Byte[])</a></td><td>
Decodes a <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> following RFC 4122</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_GuidExtensions_ToRfcGuid_2">ToRfcGuid(Byte[], Int32)</a></td><td>
Decodes a <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> following RFC 4122</td></tr></table>&nbsp;
<a href="#guidextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />