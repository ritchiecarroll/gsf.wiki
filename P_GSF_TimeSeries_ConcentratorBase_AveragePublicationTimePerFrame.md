# ConcentratorBase.AveragePublicationTimePerFrame Property 
 

Gets the average required frame publication time, in seconds.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Units_Time">Time</a> AveragePublicationTimePerFrame { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property AveragePublicationTimePerFrame As <a href="T_GSF_Units_Time">Time</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Units_Time">Time</a> AveragePublicationTimePerFrame {
	<a href="T_GSF_Units_Time">Time</a> get ();
}
```

**F#**<br />
``` F#
member AveragePublicationTimePerFrame : <a href="T_GSF_Units_Time">Time</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_AveragePublicationTimePerFrame();

```


#### Property Value
Type: <a href="T_GSF_Units_Time">Time</a>

## Remarks
If user publication function, <a href="M_GSF_TimeSeries_ConcentratorBase_PublishFrame">PublishFrame(IFrame, Int32)</a>, consistently exceeds available publishing time (i.e., `1 / <a href="P_GSF_TimeSeries_ConcentratorBase_FramesPerSecond">FramesPerSecond</a>`), concentration will fall behind.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />