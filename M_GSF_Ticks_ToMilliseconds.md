# Ticks.ToMilliseconds Method 
 

Gets the <a href="T_GSF_Ticks">Ticks</a> value in equivalent number of milliseconds.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ToMilliseconds()
```

**VB**<br />
``` VB
Public Function ToMilliseconds As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ToMilliseconds()
```

**F#**<br />
``` F#
member ToMilliseconds : unit -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
function ToMilliseconds();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Value of <a href="T_GSF_Ticks">Ticks</a> in milliseconds.

## Remarks
If <a href="T_GSF_Ticks">Ticks</a> value represents an instant in time, returned value will represent the number of milliseconds that have elapsed since 12:00:00 midnight, January 1, 0001.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="Overload_GSF_Ticks_ToMilliseconds">ToMilliseconds Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />