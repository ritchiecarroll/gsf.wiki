# OutputAdapterBase.UseAsyncConnect Property 
 

Gets flag that determines if the data output stream connects asynchronously.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected abstract <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseAsyncConnect { get; }
```

**VB**<br />
``` VB
Protected MustOverride ReadOnly Property UseAsyncConnect As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
protected:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseAsyncConnect {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () abstract;
}
```

**F#**<br />
``` F#
abstract UseAsyncConnect : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_UseAsyncConnect();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
Derived classes should return true when data output stream connects asynchronously, otherwise return false.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />