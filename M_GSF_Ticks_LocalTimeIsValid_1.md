# Ticks.LocalTimeIsValid Method (Double, Double)
 

Determines if time, represented by <a href="T_GSF_Ticks">Ticks</a> value in local time, is valid by comparing it to the system clock.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> LocalTimeIsValid(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> lagTime,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> leadTime
)
```

**VB**<br />
``` VB
Public Function LocalTimeIsValid ( 
	lagTime As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	leadTime As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> LocalTimeIsValid(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> lagTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> leadTime
)
```

**F#**<br />
``` F#
member LocalTimeIsValid : 
        lagTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        leadTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function LocalTimeIsValid(lagTime, leadTime);
```


#### Parameters
&nbsp;<dl><dt>lagTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The allowed lag time, in seconds, before assuming time is too old to be valid.</dd><dt>leadTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The allowed lead time, in seconds, before assuming time is too advanced to be valid.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True, if local time represented by <a href="T_GSF_Ticks">Ticks</a> value, is within the specified range.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*lagTime* and *leadTime* must be greater than zero, but can be less than one.</td></tr></table>

## Remarks
Time, represented by <a href="T_GSF_Ticks">Ticks</a> value, is considered valid if it exists within the specified *lagTime* and *leadTime* range of local system clock time. Note that *lagTime* and *leadTime* must be greater than zero, but can be set to sub-second intervals.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="Overload_GSF_Ticks_LocalTimeIsValid">LocalTimeIsValid Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />