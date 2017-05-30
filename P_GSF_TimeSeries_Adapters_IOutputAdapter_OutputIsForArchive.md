# IOutputAdapter.OutputIsForArchive Property 
 

Returns a flag that determines if measurements sent to this <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a> are destined for archival.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> OutputIsForArchive { get; }
```

**VB**<br />
``` VB
ReadOnly Property OutputIsForArchive As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> OutputIsForArchive {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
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

## Remarks
This property allows the <a href="T_GSF_TimeSeries_Adapters_OutputAdapterCollection">OutputAdapterCollection</a> to calculate statistics on how many measurements have been archived per minute. Historians would normally set this property to `true`; other custom exports would set this property to `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter Interface</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />