# FtpDataStream.SetLength Method 
 

Sets the length of the current stream.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void SetLength(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> len
)
```

**VB**<br />
``` VB
Public Overrides Sub SetLength ( 
	len As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
)
```

**C++**<br />
``` C++
public:
virtual void SetLength(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> len
) override
```

**F#**<br />
``` F#
abstract SetLength : 
        len : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> unit 
override SetLength : 
        len : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function SetLength(len);
```


#### Parameters
&nbsp;<dl><dt>len</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The desired length of the current stream in bytes.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpDataStream">FtpDataStream Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />