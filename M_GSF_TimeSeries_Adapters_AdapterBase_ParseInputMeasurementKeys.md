# AdapterBase.ParseInputMeasurementKeys Method 
 

Parses input measurement keys from connection string setting.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] ParseInputMeasurementKeys(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> dataSource,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowSelect,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> measurementTable = "ActiveMeasurements"
)
```

**VB**<br />
``` VB
Public Shared Function ParseInputMeasurementKeys ( 
	dataSource As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>,
	allowSelect As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional measurementTable As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "ActiveMeasurements"
) As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ ParseInputMeasurementKeys(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ dataSource, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowSelect, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ measurementTable = L"ActiveMeasurements"
)
```

**F#**<br />
``` F#
static member ParseInputMeasurementKeys : 
        dataSource : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> * 
        allowSelect : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?measurementTable : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _measurementTable = defaultArg measurementTable "ActiveMeasurements"
*)
-> <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.AdapterBase.ParseInputMeasurementKeys = function(dataSource, allowSelect, value, measurementTable);
```


#### Parameters
&nbsp;<dl><dt>dataSource</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">System.Data.DataSet</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> used to define input measurement keys.</dd><dt>allowSelect</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if database access via "SELECT" statement should be allowed for defining input measurement keys (see remarks about security).</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Value of setting used to define input measurement keys, typically "inputMeasurementKeys".</dd><dt>measurementTable (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Measurement table name used to load additional meta-data; this is not used when specifying a FILTER expression.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[]<br />User selected input measurement keys.

## Remarks
Security warning: allowing SELECT statements, i.e., setting *allowSelect* to `true`, should only be allowed in cases where SQL injection would not be an issue (e.g., in places where a user can already access the database and would have nothing to gain via an injection attack).

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />