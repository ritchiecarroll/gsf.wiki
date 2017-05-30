# AdapterCollectionBase(*T*).TryInitializeAdapterByID Method 
 

Attempts to initialize (or reinitialize) an individual <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> based on its ID.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryInitializeAdapterByID(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> id
)
```

**VB**<br />
``` VB
Public Overridable Function TryInitializeAdapterByID ( 
	id As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryInitializeAdapterByID(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> id
)
```

**F#**<br />
``` F#
abstract TryInitializeAdapterByID : 
        id : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override TryInitializeAdapterByID : 
        id : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function TryInitializeAdapterByID(id);
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The numeric ID associated with the <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> to be initialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if item was successfully initialized; otherwise `false`.

#### Implements
<a href="M_GSF_TimeSeries_Adapters_IAdapterCollection_TryInitializeAdapterByID">IAdapterCollection.TryInitializeAdapterByID(UInt32)</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />