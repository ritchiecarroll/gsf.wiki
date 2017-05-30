# DataCell Constructor (DataFrame, ConfigurationCell, Boolean)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEEE1344_DataCell">DataCell</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DataCell(
	<a href="T_GSF_PhasorProtocols_IEEE1344_DataFrame">DataFrame</a> parent,
	<a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">ConfigurationCell</a> configurationCell,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> addEmptyValues
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IEEE1344_DataFrame">DataFrame</a>,
	configurationCell As <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">ConfigurationCell</a>,
	addEmptyValues As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
DataCell(
	<a href="T_GSF_PhasorProtocols_IEEE1344_DataFrame">DataFrame</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">ConfigurationCell</a>^ configurationCell, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> addEmptyValues
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IEEE1344_DataFrame">DataFrame</a> * 
        configurationCell : <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">ConfigurationCell</a> * 
        addEmptyValues : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> DataCell
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEE1344.DataCell = function(parent, configurationCell, addEmptyValues);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEEE1344_DataFrame">GSF.PhasorProtocols.IEEE1344.DataFrame</a><br />The reference to parent <a href="T_GSF_PhasorProtocols_IEEE1344_DataFrame">DataFrame</a> of this <a href="T_GSF_PhasorProtocols_IEEE1344_DataCell">DataCell</a>.</dd><dt>configurationCell</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">GSF.PhasorProtocols.IEEE1344.ConfigurationCell</a><br />The <a href="P_GSF_PhasorProtocols_IEEE1344_DataCell_ConfigurationCell">ConfigurationCell</a> associated with this <a href="T_GSF_PhasorProtocols_IEEE1344_DataCell">DataCell</a>.</dd><dt>addEmptyValues</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If `true`, adds empty values for each defined configuration cell definition.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEE1344_DataCell">DataCell Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEEE1344_DataCell__ctor">DataCell Overload</a><br /><a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344 Namespace</a><br />