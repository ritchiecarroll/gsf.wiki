# DataCell.SynchronizationIsValid Property 
 

Gets or sets flag that determines if timestamp of this <a href="T_GSF_PhasorProtocols_FNET_DataCell">DataCell</a> is valid based on GPS lock.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SynchronizationIsValid { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property SynchronizationIsValid As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SynchronizationIsValid {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () override;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value) override;
}
```

**F#**<br />
``` F#
abstract SynchronizationIsValid : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
override SynchronizationIsValid : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_SynchronizationIsValid();
function set_SynchronizationIsValid(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IDataCell_SynchronizationIsValid">IDataCell.SynchronizationIsValid</a><br />

## Remarks
F-NET defines synchronization validity as a derived value based on the number of available satellites, i.e., synchronization is valid if number of visible sattellites is greater than zero.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FNET_DataCell">DataCell Class</a><br /><a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET Namespace</a><br />