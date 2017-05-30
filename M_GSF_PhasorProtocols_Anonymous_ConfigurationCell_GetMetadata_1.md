# ConfigurationCell.GetMetadata Method (Dictionary(String, MeasurementKey), SignalKind, Int32, Int32)
 

Get <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> for specified <a href="T_GSF_Units_EE_SignalKind">SignalKind</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> GetMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> lookup,
	<a href="T_GSF_Units_EE_SignalKind">SignalKind</a> type,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**VB**<br />
``` VB
Public Function GetMetadata ( 
	lookup As <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>),
	type As <a href="T_GSF_Units_EE_SignalKind">SignalKind</a>,
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a>^ GetMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ lookup, 
	<a href="T_GSF_Units_EE_SignalKind">SignalKind</a> type, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**F#**<br />
``` F#
member GetMetadata : 
        lookup : <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> * 
        type : <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> 

```

**JavaScript**<br />
``` JavaScript
function GetMetadata(lookup, type, index, count);
```


#### Parameters
&nbsp;<dl><dt>lookup</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">System.Collections.Generic.Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>)<br />A lookup table by signal reference.</dd><dt>type</dt><dd>Type: <a href="T_GSF_Units_EE_SignalKind">GSF.Units.EE.SignalKind</a><br /><a href="T_GSF_Units_EE_SignalKind">SignalKind</a> to request signal reference for.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> to request signal reference for.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of signals defined for this <a href="T_GSF_Units_EE_SignalKind">SignalKind</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a><br />The MeasurementMetadata for a given <a href="T_GSF_Units_EE_SignalKind">SignalKind</a>. Null if it does not exist.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">ConfigurationCell Class</a><br /><a href="Overload_GSF_PhasorProtocols_Anonymous_ConfigurationCell_GetMetadata">GetMetadata Overload</a><br /><a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous Namespace</a><br />