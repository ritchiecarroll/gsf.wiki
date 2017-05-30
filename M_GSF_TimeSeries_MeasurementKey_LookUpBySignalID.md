# MeasurementKey.LookUpBySignalID Method 
 

Looks up the measurement key associated with the given signal ID.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> LookUpBySignalID(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> signalID
)
```

**VB**<br />
``` VB
Public Shared Function LookUpBySignalID ( 
	signalID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^ LookUpBySignalID(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> signalID
)
```

**F#**<br />
``` F#
static member LookUpBySignalID : 
        signalID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.MeasurementKey.LookUpBySignalID = function(signalID);
```


#### Parameters
&nbsp;<dl><dt>signalID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The signal ID of the measurement key.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a><br />The measurement key associated with the given signal ID.

## Remarks
If no measurement key is found with the given signal ID, this method returns <a href="F_GSF_TimeSeries_MeasurementKey_Undefined">Undefined</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />