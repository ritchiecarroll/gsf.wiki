# ActionAdapterBase.SetInitializedState Method 
 

Manually sets the initialized state of the <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Manually sets the initialized state of the action adapter.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })]
public virtual void SetInitializedState(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialized
)
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Manually sets the initialized state of the action adapter.", 
	New <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>() { ... })>
Public Overridable Sub SetInitializedState ( 
	initialized As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>(L"Manually sets the initialized state of the action adapter.", 
	__gc new array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ { ... })]
virtual void SetInitializedState(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialized
)
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Manually sets the initialized state of the action adapter.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
abstract SetInitializedState : 
        initialized : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Manually sets the initialized state of the action adapter.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
override SetInitializedState : 
        initialized : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function SetInitializedState(initialized);
```


#### Parameters
&nbsp;<dl><dt>initialized</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Desired initialized state.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />