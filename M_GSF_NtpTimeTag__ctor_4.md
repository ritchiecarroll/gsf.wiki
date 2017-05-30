# NtpTimeTag Constructor (UInt64)
 

Creates a new <a href="T_GSF_NtpTimeTag">NtpTimeTag</a>, given 64-bit NTP timestamp.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public NtpTimeTag(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> timestamp
)
```

**VB**<br />
``` VB
Public Sub New ( 
	timestamp As <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ULong</a>
)
```

**C++**<br />
``` C++
public:
NtpTimeTag(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> timestamp
)
```

**F#**<br />
``` F#
new : 
        timestamp : <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">uint64</a> -> NtpTimeTag
```

**JavaScript**<br />
``` JavaScript
GSF.NtpTimeTag = function(timestamp);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />NTP timestamp containing number of seconds since 1/1/1900 in high-word and fractional seconds in low-word.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_NtpTimeTag">NtpTimeTag Class</a><br /><a href="Overload_GSF_NtpTimeTag__ctor">NtpTimeTag Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />