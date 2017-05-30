# FtpInputDataStream.WriteByte Method 
 

Cannot write to input stream, method is not supported.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void WriteByte(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> b
)
```

**VB**<br />
``` VB
Public Overrides Sub WriteByte ( 
	b As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>
)
```

**C++**<br />
``` C++
public:
virtual void WriteByte(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> b
) override
```

**F#**<br />
``` F#
abstract WriteByte : 
        b : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> -> unit 
override WriteByte : 
        b : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function WriteByte(b);
```


#### Parameters
&nbsp;<dl><dt>b</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> to write.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Cannot write to input stream.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpInputDataStream">FtpInputDataStream Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />