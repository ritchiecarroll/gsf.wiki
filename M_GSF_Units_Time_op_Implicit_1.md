# Time&nbsp;Implicit Conversion (Time to TimeSpan)
 

Implicitly converts <a href="T_GSF_Units_Time">Time</a>, represented in seconds, to a <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static implicit operator <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> (
	<a href="T_GSF_Units_Time">Time</a> value
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	value As <a href="T_GSF_Units_Time">Time</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>
```

**C++**<br />
``` C++
static implicit operator <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> (
	<a href="T_GSF_Units_Time">Time</a> value
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_GSF_Units_Time">GSF.Units.Time</a><br />A <a href="T_GSF_Units_Time">Time</a> object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> object.

## See Also


#### Reference
<a href="T_GSF_Units_Time">Time Structure</a><br /><a href="Overload_GSF_Units_Time_op_Implicit">Implicit Overload</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />