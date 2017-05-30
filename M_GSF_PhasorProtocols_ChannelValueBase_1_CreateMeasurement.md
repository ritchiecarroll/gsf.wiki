# ChannelValueBase(*T*).CreateMeasurement Method 
 

Creates a new <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value for specified composite value for this <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> CreateMeasurement(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> valueIndex
)
```

**VB**<br />
``` VB
Protected Overridable Function CreateMeasurement ( 
	valueIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ CreateMeasurement(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> valueIndex
)
```

**F#**<br />
``` F#
abstract CreateMeasurement : 
        valueIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> 
override CreateMeasurement : 
        valueIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> 
```

**JavaScript**<br />
``` JavaScript
function CreateMeasurement(valueIndex);
```


#### Parameters
&nbsp;<dl><dt>valueIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Composite value index for which to derive new <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a><br />New <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value for specified composite value for this <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />