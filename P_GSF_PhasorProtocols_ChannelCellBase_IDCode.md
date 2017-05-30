# ChannelCellBase.IDCode Property 
 

Gets or sets the numeric ID code for this <a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> IDCode { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property IDCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> IDCode {
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> value);
}
```

**F#**<br />
``` F#
abstract IDCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> with get, set
override IDCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_IDCode();
function set_IDCode(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelCell_IDCode">IChannelCell.IDCode</a><br />

## Remarks
Most phasor measurement devices define some kind of numeric identifier (e.g., a hardware identifier coded into the device ROM); this is the abstract representation of this identifier.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelCellBase">ChannelCellBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />