# ConfigurationFrameBase Constructor (UInt16, ConfigurationCellCollection, Ticks, UInt16)
 

Creates a new <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected ConfigurationFrameBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode,
	<a href="T_GSF_PhasorProtocols_ConfigurationCellCollection">ConfigurationCellCollection</a> cells,
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> frameRate
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	cells As <a href="T_GSF_PhasorProtocols_ConfigurationCellCollection">ConfigurationCellCollection</a>,
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	frameRate As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
)
```

**C++**<br />
``` C++
protected:
ConfigurationFrameBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode, 
	<a href="T_GSF_PhasorProtocols_ConfigurationCellCollection">ConfigurationCellCollection</a>^ cells, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> frameRate
)
```

**F#**<br />
``` F#
new : 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        cells : <a href="T_GSF_PhasorProtocols_ConfigurationCellCollection">ConfigurationCellCollection</a> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        frameRate : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> ConfigurationFrameBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.ConfigurationFrameBase = function(idCode, cells, timestamp, frameRate);
```


#### Parameters
&nbsp;<dl><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The ID code of this <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.</dd><dt>cells</dt><dd>Type: <a href="T_GSF_PhasorProtocols_ConfigurationCellCollection">GSF.PhasorProtocols.ConfigurationCellCollection</a><br />The reference to the collection of cells for this <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.</dd><dt>frameRate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The defined frame rate of this <a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ConfigurationFrameBase">ConfigurationFrameBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_ConfigurationFrameBase__ctor">ConfigurationFrameBase Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />