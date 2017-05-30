# AdapterCollectionBase(*T*).SetItem Method 
 

Assigns a new element to the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> at the specified index.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void SetItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	T item
)
```

**VB**<br />
``` VB
Protected Overrides Sub SetItem ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	item As T
)
```

**C++**<br />
``` C++
protected:
virtual void SetItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	T item
) override
```

**F#**<br />
``` F#
abstract SetItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'T -> unit 
override SetItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'T -> unit 
```

**JavaScript**<br />
``` JavaScript
function SetItem(index, item);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index for which item should be assigned.</dd><dt>item</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">*T*</a><br />The <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> implementation to assign.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />