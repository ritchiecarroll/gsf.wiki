# ErrorLogger.SuppressInteractiveLogging Property 
 

Gets or sets flag that controls if <a href="P_GSF_ErrorManagement_ErrorLogger_Loggers">Loggers</a> requiring interaction either directly or indirectly when logging handled <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> using the <a href="M_GSF_ErrorManagement_ErrorLogger_Log">Log(Exception)</a> method are enabled.

**Namespace:**&nbsp;<a href="N_GSF_ErrorManagement">GSF.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SuppressInteractiveLogging { get; protected set; }
```

**VB**<br />
``` VB
Public Property SuppressInteractiveLogging As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Protected Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SuppressInteractiveLogging {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	protected: void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member SuppressInteractiveLogging : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_SuppressInteractiveLogging();
function set_SuppressInteractiveLogging(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger Class</a><br /><a href="N_GSF_ErrorManagement">GSF.ErrorManagement Namespace</a><br />