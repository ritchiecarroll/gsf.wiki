# Frame.Clone Method 
 

Create a copy of this <a href="T_GSF_TimeSeries_Frame">Frame</a> and its measurements.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_TimeSeries_Frame">Frame</a> Clone()
```

**VB**<br />
``` VB
Public Overridable Function Clone As <a href="T_GSF_TimeSeries_Frame">Frame</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_TimeSeries_Frame">Frame</a>^ Clone()
```

**F#**<br />
``` F#
abstract Clone : unit -> <a href="T_GSF_TimeSeries_Frame">Frame</a> 
override Clone : unit -> <a href="T_GSF_TimeSeries_Frame">Frame</a> 
```

**JavaScript**<br />
``` JavaScript
function Clone();
```


#### Return Value
Type: <a href="T_GSF_TimeSeries_Frame">Frame</a><br />A cloned <a href="T_GSF_TimeSeries_Frame">Frame</a>.

## Remarks
The measurement dictionary of this <a href="T_GSF_TimeSeries_Frame">Frame</a> is synclocked during copy.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Frame">Frame Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />