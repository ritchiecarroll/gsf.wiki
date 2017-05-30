# MultipleDestinationExporter.Initialize Method (IEnumerable(ExportDestination))
 

Initializes (or reinitializes) <a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter</a> from configuration settings.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Initialize(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_IO_ExportDestination">ExportDestination</a>> defaultDestinations
)
```

**VB**<br />
``` VB
Public Sub Initialize ( 
	defaultDestinations As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_IO_ExportDestination">ExportDestination</a>)
)
```

**C++**<br />
``` C++
public:
void Initialize(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_IO_ExportDestination">ExportDestination</a>^>^ defaultDestinations
)
```

**F#**<br />
``` F#
member Initialize : 
        defaultDestinations : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_IO_ExportDestination">ExportDestination</a>> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Initialize(defaultDestinations);
```


#### Parameters
&nbsp;<dl><dt>defaultDestinations</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_IO_ExportDestination">ExportDestination</a>)<br />Provides a default set of export destinations if none exist in configuration settings.</dd></dl>

## Remarks
If not being used as a component (i.e., user creates their own instance of this class), this method must be called in order to initialize exports. Even if used as a component this method can be called at anytime to reinitialize the exports with new configuration information.

## See Also


#### Reference
<a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter Class</a><br /><a href="Overload_GSF_IO_MultipleDestinationExporter_Initialize">Initialize Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />