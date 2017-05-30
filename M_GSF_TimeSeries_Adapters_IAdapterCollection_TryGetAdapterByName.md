# IAdapterCollection.TryGetAdapterByName Method 
 

Attempts to get the adapter with the specified *name*.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetAdapterByName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	out <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> adapter
)
```

**VB**<br />
``` VB
Function TryGetAdapterByName ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef adapter As <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetAdapterByName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>^% adapter
)
```

**F#**<br />
``` F#
abstract TryGetAdapterByName : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        adapter : <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryGetAdapterByName(name, adapter);
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of adapter to get.</dd><dt>adapter</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IAdapter">GSF.TimeSeries.Adapters.IAdapter</a><br />Adapter reference if found; otherwise null.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if adapter with the specified *name* was found; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection Interface</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />