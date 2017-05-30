# FrameParser.ReceivedCommandFrame Event
 

Occurs when an IEC 61850-90-5 <a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a> has been received.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a>>> ReceivedCommandFrame
```

**VB**<br />
``` VB
Public Event ReceivedCommandFrame As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a>^>^>^ ReceivedCommandFrame {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member ReceivedCommandFrame : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ReceivedCommandFrame(value);
function remove_ReceivedCommandFrame(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a>))

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the <a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a> that was received. 
Command frames are normally sent, not received, but there is nothing that prevents this.


## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />