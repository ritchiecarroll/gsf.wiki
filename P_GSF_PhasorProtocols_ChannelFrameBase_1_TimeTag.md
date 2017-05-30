# ChannelFrameBase(*T*).TimeTag Property 
 

Gets UNIX based time representation of the ticks of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_UnixTimeTag">UnixTimeTag</a> TimeTag { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property TimeTag As <a href="T_GSF_UnixTimeTag">UnixTimeTag</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_UnixTimeTag">UnixTimeTag</a>^ TimeTag {
	<a href="T_GSF_UnixTimeTag">UnixTimeTag</a>^ get ();
}
```

**F#**<br />
``` F#
abstract TimeTag : <a href="T_GSF_UnixTimeTag">UnixTimeTag</a> with get
override TimeTag : <a href="T_GSF_UnixTimeTag">UnixTimeTag</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_TimeTag();

```


#### Property Value
Type: <a href="T_GSF_UnixTimeTag">UnixTimeTag</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelFrame_TimeTag">IChannelFrame.TimeTag</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />