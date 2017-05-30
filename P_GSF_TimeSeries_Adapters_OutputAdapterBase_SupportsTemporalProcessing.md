# OutputAdapterBase.SupportsTemporalProcessing Property 
 

Gets the flag indicating if this <a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase</a> implementation supports temporal processing.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SupportsTemporalProcessing { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property SupportsTemporalProcessing As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SupportsTemporalProcessing {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () override;
}
```

**F#**<br />
``` F#
abstract SupportsTemporalProcessing : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override SupportsTemporalProcessing : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_SupportsTemporalProcessing();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_SupportsTemporalProcessing">IAdapter.SupportsTemporalProcessing</a><br /><a href="P_GSF_TimeSeries_Adapters_IAdapter_SupportsTemporalProcessing">IAdapter.SupportsTemporalProcessing</a><br />

## Remarks
For output adapters that archive data it is assumed that the desired behavior will be to not support temporal processing since the data being processed has already been archived (i.e., no need to attempt to rearchive old data). As a result the default behavior for an output adapter is to not support temporal processing when <a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_OutputIsForArchive">OutputIsForArchive</a> is `true`. If you have an output adapter that you want to support temporal data processing independent of the <a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_OutputIsForArchive">OutputIsForArchive</a> value, then override this property and force the base value to the desired state.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />