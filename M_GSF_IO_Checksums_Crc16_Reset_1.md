# Crc16.Reset Method (ChecksumType)
 

Resets the CRC-16 data checksum as if no update was ever called.

**Namespace:**&nbsp;<a href="N_GSF_IO_Checksums">GSF.IO.Checksums</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Reset(
	<a href="T_GSF_IO_Checksums_ChecksumType">ChecksumType</a> checksumType
)
```

**VB**<br />
``` VB
Public Sub Reset ( 
	checksumType As <a href="T_GSF_IO_Checksums_ChecksumType">ChecksumType</a>
)
```

**C++**<br />
``` C++
public:
void Reset(
	<a href="T_GSF_IO_Checksums_ChecksumType">ChecksumType</a> checksumType
)
```

**F#**<br />
``` F#
member Reset : 
        checksumType : <a href="T_GSF_IO_Checksums_ChecksumType">ChecksumType</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Reset(checksumType);
```


#### Parameters
&nbsp;<dl><dt>checksumType</dt><dd>Type: <a href="T_GSF_IO_Checksums_ChecksumType">GSF.IO.Checksums.ChecksumType</a><br />Type of CRC calculation. CRC-16 resets to 0x0000, ModBus resets to 0xFFFF</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_Checksums_Crc16">Crc16 Class</a><br /><a href="Overload_GSF_IO_Checksums_Crc16_Reset">Reset Overload</a><br /><a href="N_GSF_IO_Checksums">GSF.IO.Checksums Namespace</a><br />