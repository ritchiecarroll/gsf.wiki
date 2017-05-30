# ChannelDefinitionCollectionBase(*T*).InsertItem Method 
 

Inserts an element into the <a href="T_GSF_PhasorProtocols_ChannelDefinitionCollectionBase_1">ChannelDefinitionCollectionBase(T)</a> at the specified index.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void InsertItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	T item
)
```

**VB**<br />
``` VB
Protected Overrides Sub InsertItem ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	item As T
)
```

**C++**<br />
``` C++
protected:
virtual void InsertItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	T item
) override
```

**F#**<br />
``` F#
abstract InsertItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'T -> unit 
override InsertItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'T -> unit 
```

**JavaScript**<br />
``` JavaScript
function InsertItem(index, item);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index at which item should be inserted.</dd><dt>item</dt><dd>Type: <a href="T_GSF_PhasorProtocols_ChannelDefinitionCollectionBase_1">*T*</a><br />The object to insert.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelDefinitionCollectionBase_1">ChannelDefinitionCollectionBase(T) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />