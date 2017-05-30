# DataPublisher.GetTemporalStatus Method 
 

Gets temporal status for a specified client connection.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets temporal status for a subscriber, if any, using its enumerated index.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })]
public virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetTemporalStatus(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> clientIndex
)
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets temporal status for a subscriber, if any, using its enumerated index.", 
	New <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>() { ... })>
Public Overridable Function GetTemporalStatus ( 
	clientIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>(L"Gets temporal status for a subscriber, if any, using its enumerated index.", 
	__gc new array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ { ... })]
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetTemporalStatus(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> clientIndex
)
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets temporal status for a subscriber, if any, using its enumerated index.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
abstract GetTemporalStatus : 
        clientIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets temporal status for a subscriber, if any, using its enumerated index.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
override GetTemporalStatus : 
        clientIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function GetTemporalStatus(clientIndex);
```


#### Parameters
&nbsp;<dl><dt>clientIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Enumerated index for client connection.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />\[Missing <returns> documentation for "M:GSF.TimeSeries.Transport.DataPublisher.GetTemporalStatus(System.Int32)"\]

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />