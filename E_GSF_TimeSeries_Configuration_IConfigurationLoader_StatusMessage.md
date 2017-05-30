# IConfigurationLoader.StatusMessage Event
 

Occurs when the configuration loader has a message to provide about its current status.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Configuration">GSF.TimeSeries.Configuration</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>> StatusMessage
```

**VB**<br />
``` VB
Event StatusMessage As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>))
```

**C++**<br />
``` C++
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^>^ StatusMessage {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^>^ value);
}
```

**F#**<br />
``` F#
abstract StatusMessage : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_StatusMessage(value);
function remove_StatusMessage(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>))

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Configuration_IConfigurationLoader">IConfigurationLoader Interface</a><br /><a href="N_GSF_TimeSeries_Configuration">GSF.TimeSeries.Configuration Namespace</a><br />