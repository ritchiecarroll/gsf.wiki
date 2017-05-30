# DataFrameBase Constructor (DataCellCollection, Ticks, IConfigurationFrame)
 

Creates a new <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected DataFrameBase(
	<a href="T_GSF_PhasorProtocols_DataCellCollection">DataCellCollection</a> cells,
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> configurationFrame
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	cells As <a href="T_GSF_PhasorProtocols_DataCellCollection">DataCellCollection</a>,
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	configurationFrame As <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>
)
```

**C++**<br />
``` C++
protected:
DataFrameBase(
	<a href="T_GSF_PhasorProtocols_DataCellCollection">DataCellCollection</a>^ cells, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ configurationFrame
)
```

**F#**<br />
``` F#
new : 
        cells : <a href="T_GSF_PhasorProtocols_DataCellCollection">DataCellCollection</a> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        configurationFrame : <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> -> DataFrameBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.DataFrameBase = function(cells, timestamp, configurationFrame);
```


#### Parameters
&nbsp;<dl><dt>cells</dt><dd>Type: <a href="T_GSF_PhasorProtocols_DataCellCollection">GSF.PhasorProtocols.DataCellCollection</a><br />The reference to the collection of cells for this <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a>.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a>.</dd><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IConfigurationFrame">GSF.PhasorProtocols.IConfigurationFrame</a><br />The <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> associated with this <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_DataFrameBase__ctor">DataFrameBase Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />