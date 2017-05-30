# Export.FindRecord Method 
 

Returns the <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a> for the specified *instance* and *identifier* from the <a href="P_GSF_Historian_Exporters_Export_Records">Records</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a> FindRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> instance,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> identifier
)
```

**VB**<br />
``` VB
Public Function FindRecord ( 
	instance As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	identifier As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>^ FindRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ instance, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> identifier
)
```

**F#**<br />
``` F#
member FindRecord : 
        instance : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        identifier : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a> 

```

**JavaScript**<br />
``` JavaScript
function FindRecord(instance, identifier);
```


#### Parameters
&nbsp;<dl><dt>instance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="P_GSF_Historian_Exporters_ExportRecord_Instance">Instance</a> name of the <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a> to be retrieved.</dd><dt>identifier</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /><a href="P_GSF_Historian_Exporters_ExportRecord_Identifier">Identifier</a> of the <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a> to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a><br />An <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a> object if a match is found; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_Export">Export Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />