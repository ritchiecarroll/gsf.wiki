# ConcentratorBase.PublishFrame Method 
 

Publish <a href="T_GSF_TimeSeries_IFrame">IFrame</a> of time-aligned collection of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values that arrived within the concentrator's defined <a href="P_GSF_TimeSeries_ConcentratorBase_LagTime">LagTime</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected abstract void PublishFrame(
	<a href="T_GSF_TimeSeries_IFrame">IFrame</a> frame,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**VB**<br />
``` VB
Protected MustOverride Sub PublishFrame ( 
	frame As <a href="T_GSF_TimeSeries_IFrame">IFrame</a>,
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
protected:
virtual void PublishFrame(
	<a href="T_GSF_TimeSeries_IFrame">IFrame</a>^ frame, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
) abstract
```

**F#**<br />
``` F#
abstract PublishFrame : 
        frame : <a href="T_GSF_TimeSeries_IFrame">IFrame</a> * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function PublishFrame(frame, index);
```


#### Parameters
&nbsp;<dl><dt>frame</dt><dd>Type: <a href="T_GSF_TimeSeries_IFrame">GSF.TimeSeries.IFrame</a><br /><a href="T_GSF_TimeSeries_IFrame">IFrame</a> of measurements with the same timestamp that arrived within <a href="P_GSF_TimeSeries_ConcentratorBase_LagTime">LagTime</a> that are ready for processing.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of <a href="T_GSF_TimeSeries_IFrame">IFrame</a> within a second ranging from zero to `<a href="P_GSF_TimeSeries_ConcentratorBase_FramesPerSecond">FramesPerSecond</a> - 1`.</dd></dl>

## Remarks
If user implemented publication function consistently exceeds available publishing time (i.e., `1 / <a href="P_GSF_TimeSeries_ConcentratorBase_FramesPerSecond">FramesPerSecond</a>` seconds), concentration will fall behind. A small amount of this time is required by the <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a> for processing overhead, so actual total time available for user function process will always be slightly less than `1 / <a href="P_GSF_TimeSeries_ConcentratorBase_FramesPerSecond">FramesPerSecond</a>` seconds.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />