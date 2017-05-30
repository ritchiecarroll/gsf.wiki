# DataPublisher.EncryptPayload Property 
 

Gets or sets flag that determines whether data sent over the data channel should be encrypted.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(false)]
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> EncryptPayload { get; set; }
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(false)>
Public Property EncryptPayload As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(false)]
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> EncryptPayload {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(false)>]
member EncryptPayload : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_EncryptPayload();
function set_EncryptPayload(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
This value is only relevant if <a href="P_GSF_TimeSeries_Transport_DataPublisher_RequireAuthentication">RequireAuthentication</a> is true.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />