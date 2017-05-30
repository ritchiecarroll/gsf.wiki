# MultiProtocolFrameParser.ConnectionException Event
 

Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered during connection attempt to a device.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>> ConnectionException
```

**VB**<br />
``` VB
Public Event ConnectionException As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ ConnectionException {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
}
```

**F#**<br />
``` F#
member ConnectionException : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ConnectionException(value);
function remove_ConnectionException(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>))

## Remarks
<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is the exception that occurred during the connection attempt.<br /><a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is the number of connections attempted so far.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />