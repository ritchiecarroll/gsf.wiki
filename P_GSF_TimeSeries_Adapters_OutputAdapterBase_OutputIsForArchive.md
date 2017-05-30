# OutputAdapterBase.OutputIsForArchive Property 
 

Gets the flag that determines if measurements sent to this <a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase</a> are destined for archival.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> OutputIsForArchive { get; }
```

**VB**<br />
``` VB
Public MustOverride ReadOnly Property OutputIsForArchive As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> OutputIsForArchive {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () abstract;
}
```

**F#**<br />
``` F#
abstract OutputIsForArchive : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_OutputIsForArchive();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IOutputAdapter_OutputIsForArchive">IOutputAdapter.OutputIsForArchive</a><br />

## Remarks
This property allows the <a href="T_GSF_TimeSeries_Adapters_OutputAdapterCollection">OutputAdapterCollection</a> to calculate statistics on how many measurements have been archived per minute. Historians would normally set this property to `true`; other custom exports would set this property to `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />