# ChannelCellBase Constructor (IChannelFrame, UInt16)
 

Creates a new <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected ChannelCellBase(
	<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>,
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
)
```

**C++**<br />
``` C++
protected:
ChannelCellBase(
	<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> * 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> ChannelCellBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.ChannelCellBase = function(parent, idCode);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IChannelFrame">GSF.PhasorProtocols.IChannelFrame</a><br />A reference to the parent <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> for this <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a>.</dd><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The numeric ID code for this <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_ChannelCellBase__ctor">ChannelCellBase Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />