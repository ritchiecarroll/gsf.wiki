# FtpDataStream.ReadByte Method 
 

Reads a byte from the stream and advances the position within the stream by one byte, or returns -1 if at the end of the stream.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ReadByte()
```

**VB**<br />
``` VB
Public Overrides Function ReadByte As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ReadByte() override
```

**F#**<br />
``` F#
abstract ReadByte : unit -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override ReadByte : unit -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function ReadByte();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The unsigned byte cast to an Int32, or -1 if at the end of the stream.

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpDataStream">FtpDataStream Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />