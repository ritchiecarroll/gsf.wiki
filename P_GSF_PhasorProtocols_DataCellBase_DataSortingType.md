# DataCellBase.DataSortingType Property 
 

Gets or sets <a href="T_GSF_PhasorProtocols_DataSortingType">DataSortingType</a> of this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract <a href="T_GSF_PhasorProtocols_DataSortingType">DataSortingType</a> DataSortingType { get; set; }
```

**VB**<br />
``` VB
Public MustOverride Property DataSortingType As <a href="T_GSF_PhasorProtocols_DataSortingType">DataSortingType</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_DataSortingType">DataSortingType</a> DataSortingType {
	<a href="T_GSF_PhasorProtocols_DataSortingType">DataSortingType</a> get () abstract;
	void set (<a href="T_GSF_PhasorProtocols_DataSortingType">DataSortingType</a> value) abstract;
}
```

**F#**<br />
``` F#
abstract DataSortingType : <a href="T_GSF_PhasorProtocols_DataSortingType">DataSortingType</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DataSortingType();
function set_DataSortingType(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_DataSortingType">DataSortingType</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IDataCell_DataSortingType">IDataCell.DataSortingType</a><br />

## Remarks
This value is used to abstractly assign the protocol independent set of <a href="P_GSF_PhasorProtocols_DataCellBase_CommonStatusFlags">CommonStatusFlags</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />