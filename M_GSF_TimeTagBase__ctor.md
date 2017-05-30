# TimeTagBase Constructor (Int64, Ticks)
 

Creates a new <a href="T_GSF_TimeTagBase">TimeTagBase</a>, given standard .NET <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected TimeTagBase(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> baseDateOffsetTicks,
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	baseDateOffsetTicks As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	timestamp As <a href="T_GSF_Ticks">Ticks</a>
)
```

**C++**<br />
``` C++
protected:
TimeTagBase(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> baseDateOffsetTicks, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**F#**<br />
``` F#
new : 
        baseDateOffsetTicks : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> -> TimeTagBase
```

**JavaScript**<br />
``` JavaScript
GSF.TimeTagBase = function(baseDateOffsetTicks, timestamp);
```


#### Parameters
&nbsp;<dl><dt>baseDateOffsetTicks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Ticks of timetag base.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Timestamp in <a href="T_GSF_Ticks">Ticks</a> used to create timetag from.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeTagBase">TimeTagBase Class</a><br /><a href="Overload_GSF_TimeTagBase__ctor">TimeTagBase Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />