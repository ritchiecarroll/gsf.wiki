# FrameParserBase(*TFrameIdentifier*).OnReceivedDataFrame Method 
 

Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedDataFrame">ReceivedDataFrame</a> event.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceivedDataFrame(
	<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> frame
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceivedDataFrame ( 
	frame As <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedDataFrame(
	<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>^ frame
)
```

**F#**<br />
``` F#
abstract OnReceivedDataFrame : 
        frame : <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> -> unit 
override OnReceivedDataFrame : 
        frame : <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceivedDataFrame(frame);
```


#### Parameters
&nbsp;<dl><dt>frame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IDataFrame">GSF.PhasorProtocols.IDataFrame</a><br /><a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> to send to <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedDataFrame">ReceivedDataFrame</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />