# DataFrame Constructor (Ticks, FrameSize, UInt32)
 

Creates a new <a href="T_GSF_PhasorProtocols_SelFastMessage_DataFrame">DataFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DataFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="T_GSF_PhasorProtocols_SelFastMessage_FrameSize">FrameSize</a> frameSize,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> idCode
)
```

**VB**<br />
``` VB
Public Sub New ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	frameSize As <a href="T_GSF_PhasorProtocols_SelFastMessage_FrameSize">FrameSize</a>,
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
)
```

**C++**<br />
``` C++
public:
DataFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="T_GSF_PhasorProtocols_SelFastMessage_FrameSize">FrameSize</a> frameSize, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> idCode
)
```

**F#**<br />
``` F#
new : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        frameSize : <a href="T_GSF_PhasorProtocols_SelFastMessage_FrameSize">FrameSize</a> * 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> DataFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.SelFastMessage.DataFrame = function(timestamp, frameSize, idCode);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_SelFastMessage_DataFrame">DataFrame</a>.</dd><dt>frameSize</dt><dd>Type: <a href="T_GSF_PhasorProtocols_SelFastMessage_FrameSize">GSF.PhasorProtocols.SelFastMessage.FrameSize</a><br />The SEL Fast Message frame size of this <a href="T_GSF_PhasorProtocols_SelFastMessage_DataFrame">DataFrame</a>.</dd><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The SEL Fast Message destination address (PMADDR setting) for this <a href="T_GSF_PhasorProtocols_SelFastMessage_DataFrame">DataFrame</a></dd></dl>

## Remarks
This constructor is used by a consumer to generate a SEL Fast Message data frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_DataFrame">DataFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_SelFastMessage_DataFrame__ctor">DataFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />