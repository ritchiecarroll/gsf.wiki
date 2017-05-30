# IaonSession.Initialize Method 
 

Initialize and start adapters.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Initialize(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> autoStart = true
)
```

**VB**<br />
``` VB
Public Overridable Sub Initialize ( 
	Optional autoStart As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
)
```

**C++**<br />
``` C++
public:
virtual void Initialize(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> autoStart = true
)
```

**F#**<br />
``` F#
abstract Initialize : 
        ?autoStart : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _autoStart = defaultArg autoStart true
*)
-> unit 
override Initialize : 
        ?autoStart : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _autoStart = defaultArg autoStart true
*)
-> unit 
```

**JavaScript**<br />
``` JavaScript
function Initialize(autoStart);
```


#### Parameters
&nbsp;<dl><dt>autoStart (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Sets flag that determines if adapters should be automatically started.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />