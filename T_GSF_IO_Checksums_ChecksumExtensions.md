# ChecksumExtensions Class
 

Defines extension functions related to computing checksums.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.Checksums.ChecksumExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF_IO_Checksums">GSF.IO.Checksums</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class ChecksumExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class ChecksumExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class ChecksumExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type ChecksumExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.Checksums.ChecksumExtensions = function();

Type.createClass(
	'GSF.IO.Checksums.ChecksumExtensions');
```

The ChecksumExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Checksums_ChecksumExtensions_Adler32Checksum">Adler32Checksum</a></td><td>
Calculates the Adler-32 checksum on specified portion of a buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Checksums_ChecksumExtensions_Crc16Checksum">Crc16Checksum</a></td><td>
Calculates the CRC16 check-sum on specified portion of a buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Checksums_ChecksumExtensions_Crc32Checksum">Crc32Checksum</a></td><td>
Calculates the CRC32 check-sum on specified portion of a buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Checksums_ChecksumExtensions_CrcCCITTChecksum">CrcCCITTChecksum</a></td><td>
Calculates the CRC-CCITT check-sum on specified portion of a buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Checksums_ChecksumExtensions_ModBusCrcChecksum">ModBusCrcChecksum</a></td><td>
Calculates the CRC-ModBus check-sum on specified portion of a buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Checksums_ChecksumExtensions_Xor16Checksum">Xor16Checksum</a></td><td>
Calculates word length (16-bit) XOR-based check-sum on specified portion of a buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Checksums_ChecksumExtensions_Xor32Checksum">Xor32Checksum</a></td><td>
Calculates double-word length (32-bit) XOR-based check-sum on specified portion of a buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Checksums_ChecksumExtensions_Xor64Checksum">Xor64Checksum</a></td><td>
Calculates quad-word length (64-bit) XOR-based check-sum on specified portion of a buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Checksums_ChecksumExtensions_Xor8Checksum">Xor8Checksum</a></td><td>
Calculates byte length (8-bit) XOR-based check-sum on specified portion of a buffer.</td></tr></table>&nbsp;
<a href="#checksumextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_IO_Checksums">GSF.IO.Checksums Namespace</a><br />