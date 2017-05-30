# ExporterBase.OnStatusUpdate Method 
 

Raises the <a href="E_GSF_Historian_Exporters_ExporterBase_StatusUpdate">StatusUpdate</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnStatusUpdate(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> status
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnStatusUpdate ( 
	status As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnStatusUpdate(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ status
)
```

**F#**<br />
``` F#
abstract OnStatusUpdate : 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
override OnStatusUpdate : 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnStatusUpdate(status);
```


#### Parameters
&nbsp;<dl><dt>status</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Status update message to send to <a href="E_GSF_Historian_Exporters_ExporterBase_StatusUpdate">StatusUpdate</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExporterBase">ExporterBase Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />