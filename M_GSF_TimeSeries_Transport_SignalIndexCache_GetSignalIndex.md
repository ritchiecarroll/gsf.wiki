# SignalIndexCache.GetSignalIndex Method 
 

Gets runtime signal index for given <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> signal ID.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> GetSignalIndex(
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> key
)
```

**VB**<br />
``` VB
Public Function GetSignalIndex ( 
	key As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> GetSignalIndex(
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^ key
)
```

**F#**<br />
``` F#
member GetSignalIndex : 
        key : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> 

```

**JavaScript**<br />
``` JavaScript
function GetSignalIndex(key);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementKey">GSF.TimeSeries.MeasurementKey</a><br />The <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> used to lookup associated runtime signal index.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a><br />Runtime signal index for given <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>*key*.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />