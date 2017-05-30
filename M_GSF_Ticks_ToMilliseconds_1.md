# Ticks.ToMilliseconds Method (Ticks)
 

Converts *value*, in 100-nanosecond tick intervals, to milliseconds.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ToMilliseconds(
	<a href="T_GSF_Ticks">Ticks</a> value
)
```

**VB**<br />
``` VB
Public Shared Function ToMilliseconds ( 
	value As <a href="T_GSF_Ticks">Ticks</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ToMilliseconds(
	<a href="T_GSF_Ticks">Ticks</a> value
)
```

**F#**<br />
``` F#
static member ToMilliseconds : 
        value : <a href="T_GSF_Ticks">Ticks</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Ticks.ToMilliseconds = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Number of ticks to convert to milliseconds.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Number milliseconds represented by specified *value* in ticks.

## Remarks
If *value* represents an instant in time, returned value will represent the number of milliseconds that have elapsed since 12:00:00 midnight, January 1, 0001.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="Overload_GSF_Ticks_ToMilliseconds">ToMilliseconds Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />