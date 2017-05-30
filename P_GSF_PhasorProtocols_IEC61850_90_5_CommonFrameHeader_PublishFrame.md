# CommonFrameHeader.PublishFrame Property 
 

Gets or sets delegate to method used to publish new frames.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>> PublishFrame { get; set; }
```

**VB**<br />
``` VB
Public Property PublishFrame As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>)
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>^>^ PublishFrame {
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>^>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>^>^ value);
}
```

**F#**<br />
``` F#
member PublishFrame : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_PublishFrame();
function set_PublishFrame(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>)

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />