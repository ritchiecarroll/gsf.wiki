# AllAdaptersCollection.DataSource Property 
 

Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> based data source used to load each <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>. Updates to this property will cascade to all items in this <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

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

## Remarks
Table name specified in <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_DataMember">DataMember</a> from <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_DataSource">DataSource</a> is expected to have the following table column names:<br /> ID, AdapterName, AssemblyName, TypeName, ConnectionString<br /> ID column type should be integer based, all other column types are expected to be string based.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AllAdaptersCollection">AllAdaptersCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />