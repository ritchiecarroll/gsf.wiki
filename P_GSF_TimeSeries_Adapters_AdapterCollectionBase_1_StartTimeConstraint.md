# AdapterCollectionBase(*T*).StartTimeConstraint Property 
 

Gets the start time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> StartTimeConstraint { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property StartTimeConstraint As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> StartTimeConstraint {
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> get ();
}
```

**F#**<br />
``` F#
abstract StartTimeConstraint : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> with get
override StartTimeConstraint : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_StartTimeConstraint();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_StartTimeConstraint">IAdapter.StartTimeConstraint</a><br />

## Remarks
This value will be <a href="http://msdn2.microsoft.com/en-us/library/9zf72w1a" target="_blank">MinValue</a> when start time constraint is not set - meaning the adapter is processing data in real-time.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />