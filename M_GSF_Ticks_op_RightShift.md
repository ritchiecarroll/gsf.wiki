# Ticks.RightShift Operator 
 

Returns value after right shifts of first value by the number of bits specified by second value.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Ticks">Ticks</a> operator >>(
	<a href="T_GSF_Ticks">Ticks</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> shifts
)
```

**VB**<br />
``` VB
Public Shared Operator >> ( 
	value As <a href="T_GSF_Ticks">Ticks</a>,
	shifts As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Ticks">Ticks</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Ticks">Ticks</a> operator >>(
	<a href="T_GSF_Ticks">Ticks</a> value, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> shifts
)
```

**F#**<br />
``` F#
static let inline (>>>)
        value : <a href="T_GSF_Ticks">Ticks</a> * 
        shifts : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>  : <a href="T_GSF_Ticks">Ticks</a>
```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br /><a href="T_GSF_Ticks">Ticks</a> value to shift.</dd><dt>shifts</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /><a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> number of bits to shift.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Ticks">Ticks</a><br /><a href="T_GSF_Ticks">Ticks</a> value representing the result.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="N_GSF">GSF Namespace</a><br />