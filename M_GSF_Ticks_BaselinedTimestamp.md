# Ticks.BaselinedTimestamp Method 
 

Creates a new <a href="T_GSF_Ticks">Ticks</a> value that represents a base-lined timestamp, in 100-nanoseconds intervals, that begins at the beginning of the specified time interval.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Ticks">Ticks</a> BaselinedTimestamp(
	<a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a> interval
)
```

**VB**<br />
``` VB
Public Function BaselinedTimestamp ( 
	interval As <a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a>
) As <a href="T_GSF_Ticks">Ticks</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Ticks">Ticks</a> BaselinedTimestamp(
	<a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a> interval
)
```

**F#**<br />
``` F#
member BaselinedTimestamp : 
        interval : <a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a> -> <a href="T_GSF_Ticks">Ticks</a> 

```

**JavaScript**<br />
``` JavaScript
function BaselinedTimestamp(interval);
```


#### Parameters
&nbsp;<dl><dt>interval</dt><dd>Type: <a href="T_GSF_BaselineTimeInterval">GSF.BaselineTimeInterval</a><br /><a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a> to which <a href="T_GSF_Ticks">Ticks</a> timestamp should be base-lined.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Ticks">Ticks</a><br />A new <a href="T_GSF_Ticks">Ticks</a> value that represents a base-lined timestamp, in 100-nanoseconds intervals, that begins at the specified <a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a>.

## Remarks
Base-lining to the <a href="T_GSF_BaselineTimeInterval">Second</a> would return the <a href="T_GSF_Ticks">Ticks</a> value starting at zero milliseconds.<br /> Base-lining to the <a href="T_GSF_BaselineTimeInterval">Minute</a> would return the <a href="T_GSF_Ticks">Ticks</a> value starting at zero seconds and milliseconds.<br /> Base-lining to the <a href="T_GSF_BaselineTimeInterval">Hour</a> would return the <a href="T_GSF_Ticks">Ticks</a> value starting at zero minutes, seconds and milliseconds.<br /> Base-lining to the <a href="T_GSF_BaselineTimeInterval">Day</a> would return the <a href="T_GSF_Ticks">Ticks</a> value starting at zero hours, minutes, seconds and milliseconds.<br /> Base-lining to the <a href="T_GSF_BaselineTimeInterval">Month</a> would return the <a href="T_GSF_Ticks">Ticks</a> value starting at day one, zero hours, minutes, seconds and milliseconds.<br /> Base-lining to the <a href="T_GSF_BaselineTimeInterval">Year</a> would return the <a href="T_GSF_Ticks">Ticks</a> value starting at month one, day one, zero hours, minutes, seconds and milliseconds.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="N_GSF">GSF Namespace</a><br />