# TimeTagBase Constructor (Int64, Decimal)
 

Creates a new <a href="T_GSF_TimeTagBase">TimeTagBase</a>, given number base time (in ticks) and seconds since base time.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected TimeTagBase(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> baseDateOffsetTicks,
	<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> seconds
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	baseDateOffsetTicks As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	seconds As <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>
)
```

**C++**<br />
``` C++
protected:
TimeTagBase(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> baseDateOffsetTicks, 
	<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a> seconds
)
```

**F#**<br />
``` F#
new : 
        baseDateOffsetTicks : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        seconds : <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> -> TimeTagBase
```

**JavaScript**<br />
``` JavaScript
GSF.TimeTagBase = function(baseDateOffsetTicks, seconds);
```


#### Parameters
&nbsp;<dl><dt>baseDateOffsetTicks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Ticks of timetag base.</dd><dt>seconds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">System.Decimal</a><br />Number of seconds since base time.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeTagBase">TimeTagBase Class</a><br /><a href="Overload_GSF_TimeTagBase__ctor">TimeTagBase Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />