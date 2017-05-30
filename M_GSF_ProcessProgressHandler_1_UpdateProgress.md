# ProcessProgressHandler(*TUnit*).UpdateProgress Method 
 

Calls callback function with updated <a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit)</a> instance so consumer can track progress.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void UpdateProgress(
	TUnit completed
)
```

**VB**<br />
``` VB
Public Sub UpdateProgress ( 
	completed As TUnit
)
```

**C++**<br />
``` C++
public:
void UpdateProgress(
	TUnit completed
)
```

**F#**<br />
``` F#
member UpdateProgress : 
        completed : 'TUnit -> unit 

```

**JavaScript**<br />
``` JavaScript
function UpdateProgress(completed);
```


#### Parameters
&nbsp;<dl><dt>completed</dt><dd>Type: <a href="T_GSF_ProcessProgressHandler_1">*TUnit*</a><br />Number of units completed processing so far.</dd></dl>

## Remarks
Note that assigning a value to the <a href="P_GSF_ProcessProgressHandler_1_Complete">Complete</a> property will have the same effect as calling this method.

## See Also


#### Reference
<a href="T_GSF_ProcessProgressHandler_1">ProcessProgressHandler(TUnit) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />