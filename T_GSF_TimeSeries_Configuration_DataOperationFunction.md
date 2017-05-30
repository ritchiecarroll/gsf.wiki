# DataOperationFunction Delegate
 

Defines a method signature for a bootstrap data source operation.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Configuration">GSF.TimeSeries.Configuration</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate void DataOperationFunction(
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> database,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> nodeIDQueryString,
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> trackingVersion,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> arguments,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> statusMessage,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> processException
)
```

**VB**<br />
``` VB
Public Delegate Sub DataOperationFunction ( 
	database As <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a>,
	nodeIDQueryString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	trackingVersion As <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ULong</a>,
	arguments As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	statusMessage As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>),
	processException As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)
)
```

**C++**<br />
``` C++
public delegate void DataOperationFunction(
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a>^ database, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ nodeIDQueryString, 
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> trackingVersion, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ arguments, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ statusMessage, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ processException
)
```

**F#**<br />
``` F#
type DataOperationFunction = 
    delegate of 
        database : <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> * 
        nodeIDQueryString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        trackingVersion : <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">uint64</a> * 
        arguments : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        statusMessage : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> * 
        processException : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> -> unit
```

**JavaScript**<br />
``` JavaScript
function(database, nodeIDQueryString, trackingVersion, arguments, statusMessage, processException);
```


#### Parameters
&nbsp;<dl><dt>database</dt><dd>Type: <a href="T_GSF_Data_AdoDataConnection">GSF.Data.AdoDataConnection</a><br />Connection to database.</dd><dt>nodeIDQueryString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Formatted node ID Guid query string.</dd><dt>trackingVersion</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />Latest version of the configuration to which data operations were previously applied.</dd><dt>arguments</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Optional data operation arguments.</dd><dt>statusMessage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Reference to host status message function.</dd><dt>processException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Reference to host process exception function.</dd></dl>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Configuration">GSF.TimeSeries.Configuration Namespace</a><br />