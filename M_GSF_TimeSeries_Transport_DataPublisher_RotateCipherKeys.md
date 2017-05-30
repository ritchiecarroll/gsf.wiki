# DataPublisher.RotateCipherKeys Method 
 

Rotates cipher keys for specified client connection.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Rotates cipher keys for client connection using its enumerated index.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })]
public virtual void RotateCipherKeys(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> clientIndex
)
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Rotates cipher keys for client connection using its enumerated index.", 
	New <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>() { ... })>
Public Overridable Sub RotateCipherKeys ( 
	clientIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>(L"Rotates cipher keys for client connection using its enumerated index.", 
	__gc new array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ { ... })]
virtual void RotateCipherKeys(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> clientIndex
)
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Rotates cipher keys for client connection using its enumerated index.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
abstract RotateCipherKeys : 
        clientIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Rotates cipher keys for client connection using its enumerated index.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
override RotateCipherKeys : 
        clientIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function RotateCipherKeys(clientIndex);
```


#### Parameters
&nbsp;<dl><dt>clientIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Enumerated index for client connection.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />