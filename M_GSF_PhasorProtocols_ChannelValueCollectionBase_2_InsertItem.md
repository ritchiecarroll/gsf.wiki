# ChannelValueCollectionBase(*TDefinition*, *TValue*).InsertItem Method 
 

Inserts an element into the <a href="T_GSF_PhasorProtocols_ChannelValueCollectionBase_2">ChannelValueCollectionBase(TDefinition, TValue)</a> at the specified index.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void InsertItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	TValue item
)
```

**VB**<br />
``` VB
Protected Overrides Sub InsertItem ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	item As TValue
)
```

**C++**<br />
``` C++
protected:
virtual void InsertItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	TValue item
) override
```

**F#**<br />
``` F#
abstract InsertItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'TValue -> unit 
override InsertItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'TValue -> unit 
```

**JavaScript**<br />
``` JavaScript
function InsertItem(index, item);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index at which item should be inserted.</dd><dt>item</dt><dd>Type: <a href="T_GSF_PhasorProtocols_ChannelValueCollectionBase_2">*TValue*</a><br />The object to insert.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelValueCollectionBase_2">ChannelValueCollectionBase(TDefinition, TValue) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />