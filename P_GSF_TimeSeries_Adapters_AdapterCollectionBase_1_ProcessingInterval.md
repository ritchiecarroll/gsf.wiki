# AdapterCollectionBase(*T*).ProcessingInterval Property 
 

Gets or sets the desired processing interval, in milliseconds, for the adapter collection and applies this interval to each adapter.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ProcessingInterval { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property ProcessingInterval As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ProcessingInterval {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
abstract ProcessingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
override ProcessingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ProcessingInterval();
function set_ProcessingInterval(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_ProcessingInterval">IAdapter.ProcessingInterval</a><br />

## Remarks
With the exception of the values of -1 and 0, this value specifies the desired processing interval for data, i.e., basically a delay, or timer interval, over which to process data. A value of -1 means to use the default processing interval while a value of 0 means to process data as fast as possible.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />