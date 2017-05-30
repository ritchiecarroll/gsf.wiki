# DataCellBase.SynchronizationIsValid Property 
 

Gets or sets flag that determines if timestamp of this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a> is valid based on GPS lock.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SynchronizationIsValid { get; set; }
```

**VB**<br />
``` VB
Public MustOverride Property SynchronizationIsValid As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SynchronizationIsValid {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () abstract;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value) abstract;
}
```

**F#**<br />
``` F#
abstract SynchronizationIsValid : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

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
This value is used to abstractly assign the protocol independent set of <a href="P_GSF_PhasorProtocols_DataCellBase_CommonStatusFlags">CommonStatusFlags</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />