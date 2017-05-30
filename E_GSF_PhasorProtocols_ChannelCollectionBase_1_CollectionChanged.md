# ChannelCollectionBase(*T*).CollectionChanged Event
 

Notifies listeners of dynamic changes, such as when items get added and removed or the whole list is refreshed.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/ms628284" target="_blank">NotifyCollectionChangedEventHandler</a> CollectionChanged
```

**VB**<br />
``` VB
Public Event CollectionChanged As <a href="http://msdn2.microsoft.com/en-us/library/ms628284" target="_blank">NotifyCollectionChangedEventHandler</a>
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/ms628284" target="_blank">NotifyCollectionChangedEventHandler</a>^ CollectionChanged {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/ms628284" target="_blank">NotifyCollectionChangedEventHandler</a>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/ms628284" target="_blank">NotifyCollectionChangedEventHandler</a>^ value);
}
```

**F#**<br />
``` F#
abstract CollectionChanged : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/ms628284" target="_blank">NotifyCollectionChangedEventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/ms668633" target="_blank">NotifyCollectionChangedEventArgs</a>>
override CollectionChanged : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/ms628284" target="_blank">NotifyCollectionChangedEventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/ms668633" target="_blank">NotifyCollectionChangedEventArgs</a>>
```

**JavaScript**<br />
``` JavaScript
function add_CollectionChanged(value);
function remove_CollectionChanged(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms628284" target="_blank">System.Collections.Specialized.NotifyCollectionChangedEventHandler</a>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms653382" target="_blank">INotifyCollectionChanged.CollectionChanged</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />