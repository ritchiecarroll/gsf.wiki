# ChannelFrameBase(*T*) Constructor (UInt16, IChannelCellCollection(*T*), Ticks)
 

Creates a new <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected ChannelFrameBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode,
	<a href="T_GSF_PhasorProtocols_IChannelCellCollection_1">IChannelCellCollection</a><T> cells,
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	cells As <a href="T_GSF_PhasorProtocols_IChannelCellCollection_1">IChannelCellCollection</a>(Of T),
	timestamp As <a href="T_GSF_Ticks">Ticks</a>
)
```

**C++**<br />
``` C++
protected:
ChannelFrameBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode, 
	<a href="T_GSF_PhasorProtocols_IChannelCellCollection_1">IChannelCellCollection</a><T>^ cells, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**F#**<br />
``` F#
new : 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        cells : <a href="T_GSF_PhasorProtocols_IChannelCellCollection_1">IChannelCellCollection</a><'T> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> -> ChannelFrameBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.ChannelFrameBase = function(idCode, cells, timestamp);
```


#### Parameters
&nbsp;<dl><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The ID code of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.</dd><dt>cells</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IChannelCellCollection_1">GSF.PhasorProtocols.IChannelCellCollection</a>(<a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">*T*</a>)<br />The reference to the collection of cells for this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T) Class</a><br /><a href="Overload_GSF_PhasorProtocols_ChannelFrameBase_1__ctor">ChannelFrameBase(T) Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />