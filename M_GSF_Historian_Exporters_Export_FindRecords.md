# Export.FindRecords Method 
 

Returns the <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>s for the specified *instance* from the <a href="P_GSF_Historian_Exporters_Export_Records">Records</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>> FindRecords(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> instance
)
```

**VB**<br />
``` VB
Public Function FindRecords ( 
	instance As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>^>^ FindRecords(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ instance
)
```

**F#**<br />
``` F#
member FindRecords : 
        instance : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>> 

```

**JavaScript**<br />
``` JavaScript
function FindRecords(instance);
```


#### Parameters
&nbsp;<dl><dt>instance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="P_GSF_Historian_Exporters_ExportRecord_Instance">Instance</a> name of the <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>s to be retrieved.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>)<br />An <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> object containing matching <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a>s.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_Export">Export Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />