# MultipleDestinationExporter.Initialize Method 
 

Initializes (or reinitializes) <a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter</a> from configuration settings.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Initialize()
```

**VB**<br />
``` VB
Public Sub Initialize
```

**C++**<br />
``` C++
public:
virtual void Initialize() sealed
```

**F#**<br />
``` F#
abstract Initialize : unit -> unit 
override Initialize : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Initialize();
```


#### Implements
<a href="M_GSF_ISupportLifecycle_Initialize">ISupportLifecycle.Initialize()</a><br />

## Remarks
If not being used as a component (i.e., user creates their own instance of this class), this method must be called in order to initialize exports. Event if used as a component this method can be called at anytime to reinitialize the exports with new configuration information.

## See Also


#### Reference
<a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter Class</a><br /><a href="Overload_GSF_IO_MultipleDestinationExporter_Initialize">Initialize Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />