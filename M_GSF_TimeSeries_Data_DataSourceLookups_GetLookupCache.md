# DataSourceLookups.GetLookupCache Method 
 

Gets/Creates the lookup cache for the provided dataset.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Data">GSF.TimeSeries.Data</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_Data_DataSourceLookupCache">DataSourceLookupCache</a> GetLookupCache(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> dataSet
)
```

**VB**<br />
``` VB
Public Shared Function GetLookupCache ( 
	dataSet As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>
) As <a href="T_GSF_TimeSeries_Data_DataSourceLookupCache">DataSourceLookupCache</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_TimeSeries_Data_DataSourceLookupCache">DataSourceLookupCache</a>^ GetLookupCache(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ dataSet
)
```

**F#**<br />
``` F#
static member GetLookupCache : 
        dataSet : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> -> <a href="T_GSF_TimeSeries_Data_DataSourceLookupCache">DataSourceLookupCache</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Data.DataSourceLookups.GetLookupCache = function(dataSet);
```


#### Parameters
&nbsp;<dl><dt>dataSet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">System.Data.DataSet</a><br />The non-null dataset provided by the time-series framework</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_Data_DataSourceLookupCache">DataSourceLookupCache</a><br />Lookup cache for the provided dataset.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Data_DataSourceLookups">DataSourceLookups Class</a><br /><a href="N_GSF_TimeSeries_Data">GSF.TimeSeries.Data Namespace</a><br />