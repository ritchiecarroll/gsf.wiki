# AllAdaptersCollection.AutoInitialize Property 
 

Gets flag that determines if <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> implementations are automatically initialized when they are added to the collection.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AutoInitialize { get; }
```

**VB**<br />
``` VB
Protected Overrides ReadOnly Property AutoInitialize As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
protected:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AutoInitialize {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () override;
}
```

**F#**<br />
``` F#
abstract AutoInitialize : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override AutoInitialize : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_AutoInitialize();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
We don't auto-initialize collections added to the <a href="T_GSF_TimeSeries_Adapters_AllAdaptersCollection">AllAdaptersCollection</a> since no data source will be available when the collections are being created.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AllAdaptersCollection">AllAdaptersCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />