# ChannelValueCollectionBase(*TDefinition*, *TValue*).SetItem Method 
 

Replaces the element at the specified index.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void SetItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	TValue item
)
```

**VB**<br />
``` VB
Protected Overrides Sub SetItem ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	item As TValue
)
```

**C++**<br />
``` C++
protected:
virtual void SetItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	TValue item
) override
```

**F#**<br />
``` F#
abstract SetItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'TValue -> unit 
override SetItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'TValue -> unit 
```

**JavaScript**<br />
``` JavaScript
function SetItem(index, item);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index of the element to replace.</dd><dt>item</dt><dd>Type: <a href="T_GSF_PhasorProtocols_ChannelValueCollectionBase_2">*TValue*</a><br />The new value for the element at the specified index. The value can be null for reference types.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is less than zero. -or- *index* is greater than <a href="http://msdn2.microsoft.com/en-us/library/ms132433" target="_blank">Count</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelValueCollectionBase_2">ChannelValueCollectionBase(TDefinition, TValue) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />