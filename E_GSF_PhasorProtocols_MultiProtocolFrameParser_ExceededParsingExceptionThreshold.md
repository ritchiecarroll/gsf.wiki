# MultiProtocolFrameParser.ExceededParsingExceptionThreshold Event
 

Occurs when number of parsing exceptions exceed <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_AllowedParsingExceptions">AllowedParsingExceptions</a> during <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ParsingExceptionWindow">ParsingExceptionWindow</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a> ExceededParsingExceptionThreshold
```

**VB**<br />
``` VB
Public Event ExceededParsingExceptionThreshold As <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ ExceededParsingExceptionThreshold {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
}
```

**F#**<br />
``` F#
member ExceededParsingExceptionThreshold : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_ExceededParsingExceptionThreshold(value);
function remove_ExceededParsingExceptionThreshold(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">System.EventHandler</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />