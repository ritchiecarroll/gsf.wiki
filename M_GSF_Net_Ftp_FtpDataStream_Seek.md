# FtpDataStream.Seek Method 
 

Sets the position within the current stream.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> Seek(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> offset,
	<a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a> origin
)
```

**VB**<br />
``` VB
Public Overrides Function Seek ( 
	offset As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	origin As <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> Seek(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> offset, 
	<a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a> origin
) override
```

**F#**<br />
``` F#
abstract Seek : 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        origin : <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 
override Seek : 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        origin : <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 
```

**JavaScript**<br />
``` JavaScript
function Seek(offset, origin);
```


#### Parameters
&nbsp;<dl><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />A byte offset relative to the origin parameter.</dd><dt>origin</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">System.IO.SeekOrigin</a><br />A value of type <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a> indicating the reference point used to obtain the new position.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />The new position within the current stream.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurs.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Stream does not support seeking.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>Methods were called after the stream was closed.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpDataStream">FtpDataStream Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />