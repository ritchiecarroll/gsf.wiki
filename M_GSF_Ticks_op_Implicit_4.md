# Ticks&nbsp;Implicit Conversion (Ticks to UnixTimeTag)
 

Implicitly converts <a href="T_GSF_Ticks">Ticks</a>, represented in ticks, to a <a href="T_GSF_UnixTimeTag">UnixTimeTag</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static implicit operator <a href="T_GSF_UnixTimeTag">UnixTimeTag</a> (
	<a href="T_GSF_Ticks">Ticks</a> value
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	value As <a href="T_GSF_Ticks">Ticks</a>
) As <a href="T_GSF_UnixTimeTag">UnixTimeTag</a>
```

**C++**<br />
``` C++
static implicit operator <a href="T_GSF_UnixTimeTag">UnixTimeTag</a>^ (
	<a href="T_GSF_Ticks">Ticks</a> value
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br /><a href="T_GSF_Ticks">Ticks</a> value to convert.</dd></dl>

#### Return Value
Type: <a href="T_GSF_UnixTimeTag">UnixTimeTag</a><br /><a href="T_GSF_UnixTimeTag">UnixTimeTag</a> value representing the result.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="Overload_GSF_Ticks_op_Implicit">Implicit Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />