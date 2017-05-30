# DataPublisher.DataSource Property 
 

Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> based data source used to load each <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>. Updates to this property will cascade to all items in this <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> DataSource { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property DataSource As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ DataSource {
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ get () override;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ value) override;
}
```

**F#**<br />
``` F#
abstract DataSource : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> with get, set
override DataSource : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_DataSource();
function set_DataSource(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_DataSource">IAdapter.DataSource</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />