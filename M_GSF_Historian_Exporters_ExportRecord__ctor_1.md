# ExportRecord Constructor (String, Int32)
 

Initializes a new instance of the <a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ExportRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> instance,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> identifier
)
```

**VB**<br />
``` VB
Public Sub New ( 
	instance As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	identifier As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
ExportRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ instance, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> identifier
)
```

**F#**<br />
``` F#
new : 
        instance : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        identifier : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> ExportRecord
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Exporters.ExportRecord = function(instance, identifier);
```


#### Parameters
&nbsp;<dl><dt>instance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the historian instance providing the time-series data.</dd><dt>identifier</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Historian identifier of the *instance* whose time-series data is to be exported.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_ExportRecord">ExportRecord Class</a><br /><a href="Overload_GSF_Historian_Exporters_ExportRecord__ctor">ExportRecord Overload</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />