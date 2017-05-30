# ChannelCollectionBase(*T*).OnCollectionChanged Method 
 

Raises the <a href="http://msdn2.microsoft.com/en-us/library/ms628284" target="_blank">NotifyCollectionChangedEventHandler</a> event.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnCollectionChanged(
	<a href="http://msdn2.microsoft.com/en-us/library/ms668633" target="_blank">NotifyCollectionChangedEventArgs</a> e
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnCollectionChanged ( 
	e As <a href="http://msdn2.microsoft.com/en-us/library/ms668633" target="_blank">NotifyCollectionChangedEventArgs</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnCollectionChanged(
	<a href="http://msdn2.microsoft.com/en-us/library/ms668633" target="_blank">NotifyCollectionChangedEventArgs</a>^ e
)
```

**F#**<br />
``` F#
abstract OnCollectionChanged : 
        e : <a href="http://msdn2.microsoft.com/en-us/library/ms668633" target="_blank">NotifyCollectionChangedEventArgs</a> -> unit 
override OnCollectionChanged : 
        e : <a href="http://msdn2.microsoft.com/en-us/library/ms668633" target="_blank">NotifyCollectionChangedEventArgs</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnCollectionChanged(e);
```


#### Parameters
&nbsp;<dl><dt>e</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms668633" target="_blank">System.Collections.Specialized.NotifyCollectionChangedEventArgs</a><br />Changed event arguments.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />