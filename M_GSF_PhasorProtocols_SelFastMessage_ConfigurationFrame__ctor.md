# ConfigurationFrame Constructor (FrameSize, MessagePeriod, UInt32)
 

Creates a new <a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationFrame(
	<a href="T_GSF_PhasorProtocols_SelFastMessage_FrameSize">FrameSize</a> frameSize,
	<a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> messagePeriod,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> idCode
)
```

**VB**<br />
``` VB
Public Sub New ( 
	frameSize As <a href="T_GSF_PhasorProtocols_SelFastMessage_FrameSize">FrameSize</a>,
	messagePeriod As <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a>,
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
)
```

**C++**<br />
``` C++
public:
ConfigurationFrame(
	<a href="T_GSF_PhasorProtocols_SelFastMessage_FrameSize">FrameSize</a> frameSize, 
	<a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> messagePeriod, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> idCode
)
```

**F#**<br />
``` F#
new : 
        frameSize : <a href="T_GSF_PhasorProtocols_SelFastMessage_FrameSize">FrameSize</a> * 
        messagePeriod : <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> * 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> ConfigurationFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.SelFastMessage.ConfigurationFrame = function(frameSize, messagePeriod, idCode);
```


#### Parameters
&nbsp;<dl><dt>frameSize</dt><dd>Type: <a href="T_GSF_PhasorProtocols_SelFastMessage_FrameSize">GSF.PhasorProtocols.SelFastMessage.FrameSize</a><br />A <a href="P_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame_FrameSize">FrameSize</a> object.</dd><dt>messagePeriod</dt><dd>Type: <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">GSF.PhasorProtocols.SelFastMessage.MessagePeriod</a><br />A <a href="P_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame_MessagePeriod">MessagePeriod</a> object.</dd><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a> as the id code.</dd></dl>

## Remarks
This constructor is used by a consumer to generate a SEL Fast Message configuration frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame__ctor">ConfigurationFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />