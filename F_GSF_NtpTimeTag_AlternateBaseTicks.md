# NtpTimeTag.AlternateBaseTicks Field
 

Number of ticks since since 2/7/2036 at 6h 28m 16s UTC when MSB is set.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static readonly <a href="T_GSF_Ticks">Ticks</a> AlternateBaseTicks
```

**VB**<br />
``` VB
Public Shared ReadOnly AlternateBaseTicks As <a href="T_GSF_Ticks">Ticks</a>
```

**C++**<br />
``` C++
public:
static initonly <a href="T_GSF_Ticks">Ticks</a> AlternateBaseTicks
```

**F#**<br />
``` F#
static val AlternateBaseTicks: <a href="T_GSF_Ticks">Ticks</a>
```

**JavaScript**<br />
``` JavaScript
var GSF.NtpTimeTag.AlternateBaseTicks
```


#### Field Value
Type: <a href="T_GSF_Ticks">Ticks</a>

## Remarks
According to RFC-2030, NTP dates can also be measured as the number of seconds since 2/7/2036 at 6h 28m 16s UTC if MSB is set.

## See Also


#### Reference
<a href="T_GSF_NtpTimeTag">NtpTimeTag Class</a><br /><a href="N_GSF">GSF Namespace</a><br />