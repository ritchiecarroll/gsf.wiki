# NtpTimeTag Constructor (Ticks)
 

Creates a new <a href="T_GSF_NtpTimeTag">NtpTimeTag</a>, given specified <a href="T_GSF_Ticks">Ticks</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public NtpTimeTag(
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**VB**<br />
``` VB
Public Sub New ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>
)
```

**C++**<br />
``` C++
public:
NtpTimeTag(
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**F#**<br />
``` F#
new : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> -> NtpTimeTag
```

**JavaScript**<br />
``` JavaScript
GSF.NtpTimeTag = function(timestamp);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Timestamp in <a href="T_GSF_Ticks">Ticks</a> to create Unix timetag from (minimum valid date is 1/1/1900).</dd></dl>

## Remarks
This constructor will accept a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> parameter since <a href="T_GSF_Ticks">Ticks</a> is implicitly castable to a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>.

## See Also


#### Reference
<a href="T_GSF_NtpTimeTag">NtpTimeTag Class</a><br /><a href="Overload_GSF_NtpTimeTag__ctor">NtpTimeTag Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />