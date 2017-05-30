# MultipleDestinationExporter.EndInit Method 
 

Performs necessary operations after the <a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter</a> object properties are initialized.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public void EndInit()
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Sub EndInit
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual void EndInit() sealed
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract EndInit : unit -> unit 
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override EndInit : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function EndInit();
```


#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/fed297fz" target="_blank">ISupportInitialize.EndInit()</a><br />

## Remarks
EndInit() should never be called by user-code directly. This method exists solely for use by the designer if the <a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter</a> object is consumed through the designer surface of the IDE.

## See Also


#### Reference
<a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />