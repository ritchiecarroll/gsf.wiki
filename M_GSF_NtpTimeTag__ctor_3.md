# NtpTimeTag Constructor (UInt32, UInt32)
 

Creates a new <a href="T_GSF_NtpTimeTag">NtpTimeTag</a>, given number of seconds and fractional seconds since 1/1/1900.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public NtpTimeTag(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> seconds,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> fraction
)
```

**VB**<br />
``` VB
Public Sub New ( 
	seconds As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	fraction As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
)
```

**C++**<br />
``` C++
public:
NtpTimeTag(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> seconds, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> fraction
)
```

**F#**<br />
``` F#
new : 
        seconds : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> * 
        fraction : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> NtpTimeTag
```

**JavaScript**<br />
``` JavaScript
GSF.NtpTimeTag = function(seconds, fraction);
```


#### Parameters
&nbsp;<dl><dt>seconds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Number of seconds since 1/1/1900.</dd><dt>fraction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Number of fractional seconds, in whole picoseconds.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_NtpTimeTag">NtpTimeTag Class</a><br /><a href="Overload_GSF_NtpTimeTag__ctor">NtpTimeTag Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />