# MultipleDestinationExporter.ExportDestinations Property 
 

Gets a list of currently defined <a href="T_GSF_IO_ExportDestination">ExportDestination</a>.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Content)]
public <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a><<a href="T_GSF_IO_ExportDestination">ExportDestination</a>> ExportDestinations { get; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Content)>
Public ReadOnly Property ExportDestinations As <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a>(Of <a href="T_GSF_IO_ExportDestination">ExportDestination</a>)
	Get
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>::Content)]
property <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a><<a href="T_GSF_IO_ExportDestination">ExportDestination</a>^>^ ExportDestinations {
	<a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a><<a href="T_GSF_IO_ExportDestination">ExportDestination</a>^>^ get ();
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Content)>]
member ExportDestinations : <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a><<a href="T_GSF_IO_ExportDestination">ExportDestination</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_ExportDestinations();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a>(<a href="T_GSF_IO_ExportDestination">ExportDestination</a>)

## Remarks
Use the <a href="M_GSF_IO_MultipleDestinationExporter_Initialize_1">Initialize(IEnumerable(ExportDestination))</a> method to change the export destination collection.

## See Also


#### Reference
<a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />