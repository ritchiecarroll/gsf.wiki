# NtpTimeTag.GetBaseDateOffsetTicks Method (Decimal)
 

Gets proper NTP offset based on *seconds* value, see RFC-2030.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> GetBaseDateOffsetTicks(
	<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> seconds
)
```

**VB**<br />
``` VB
Public Shared Function GetBaseDateOffsetTicks ( 
	seconds As <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> GetBaseDateOffsetTicks(
	<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a> seconds
)
```

**F#**<br />
``` F#
static member GetBaseDateOffsetTicks : 
        seconds : <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.NtpTimeTag.GetBaseDateOffsetTicks = function(seconds);
```


#### Parameters
&nbsp;<dl><dt>seconds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">System.Decimal</a><br />Seconds value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />Proper NTP offset.

## See Also


#### Reference
<a href="T_GSF_NtpTimeTag">NtpTimeTag Class</a><br /><a href="Overload_GSF_NtpTimeTag_GetBaseDateOffsetTicks">GetBaseDateOffsetTicks Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />