# ExporterBase.FindListener Method 
 

Returns the <a href="T_GSF_Historian_DataListener">DataListener</a> for the specified *listenerName* from the <a href="P_GSF_Historian_Exporters_ExporterBase_Listeners">Listeners</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_DataListener">DataListener</a> FindListener(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> listenerName
)
```

**VB**<br />
``` VB
Public Function FindListener ( 
	listenerName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Historian_DataListener">DataListener</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Historian_DataListener">DataListener</a>^ FindListener(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ listenerName
)
```

**F#**<br />
``` F#
member FindListener : 
        listenerName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Historian_DataListener">DataListener</a> 

```

**JavaScript**<br />
``` JavaScript
function FindListener(listenerName);
```


#### Parameters
&nbsp;<dl><dt>listenerName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="P_GSF_Historian_DataListener_Name">Name</a> of the <a href="T_GSF_Historian_DataListener">DataListener</a> to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_DataListener">DataListener</a><br />A <a href="T_GSF_Historian_DataListener">DataListener</a> object if a match is found; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />