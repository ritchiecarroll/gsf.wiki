# DataListener.DataExtracted Event
 

Occurs when time-series data is extracted from the received packets.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>>> DataExtracted
```

**VB**<br />
``` VB
Public Event DataExtracted As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^>^>^ DataExtracted {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^>^>^ value);
}
```

**F#**<br />
``` F#
member DataExtracted : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>>>

```

**JavaScript**<br />
``` JavaScript
function add_DataExtracted(value);
function remove_DataExtracted(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)))

## See Also


#### Reference
<a href="T_GSF_Historian_DataListener">DataListener Class</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />