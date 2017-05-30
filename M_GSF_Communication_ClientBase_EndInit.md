# ClientBase.EndInit Method 
 

Performs necessary operations after the client properties are initialized.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void EndInit()
```

**VB**<br />
``` VB
Public Sub EndInit
```

**C++**<br />
``` C++
public:
virtual void EndInit() sealed
```

**F#**<br />
``` F#
abstract EndInit : unit -> unit 
override EndInit : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function EndInit();
```


#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/fed297fz" target="_blank">ISupportInitialize.EndInit()</a><br />

## Remarks
EndInit() should never be called by user-code directly. This method exists solely for use by the designer if the server is consumed through the designer surface of the IDE.

## See Also


#### Reference
<a href="T_GSF_Communication_ClientBase">ClientBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />