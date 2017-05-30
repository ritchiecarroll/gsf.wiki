# AdapterCollectionBase(*T*).AutoStart Property 
 

Gets or sets flag indicating if adapter collection should automatically start items when <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_AutoInitialize">AutoInitialize</a> is `false`.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AutoStart { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property AutoStart As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AutoStart {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
abstract AutoStart : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
override AutoStart : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_AutoStart();
function set_AutoStart(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_AutoStart">IAdapter.AutoStart</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />