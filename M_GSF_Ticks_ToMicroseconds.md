# Ticks.ToMicroseconds Method 
 

Gets the <a href="T_GSF_Ticks">Ticks</a> value in equivalent number of microseconds.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ToMicroseconds()
```

**VB**<br />
``` VB
Public Function ToMicroseconds As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ToMicroseconds()
```

**F#**<br />
``` F#
member ToMicroseconds : unit -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
function ToMicroseconds();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Value of <a href="T_GSF_Ticks">Ticks</a> in microseconds.

## Remarks
If <a href="T_GSF_Ticks">Ticks</a> value represents an instant in time, returned value will represent the number of microseconds that have elapsed since 12:00:00 midnight, January 1, 0001.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="Overload_GSF_Ticks_ToMicroseconds">ToMicroseconds Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />