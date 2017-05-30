# ClientBase.Initialize Method 
 

Initializes the client.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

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
Initialize() is to be called by user-code directly only if the client is not consumed through the designer surface of the IDE.

## See Also


#### Reference
<a href="T_GSF_Communication_ClientBase">ClientBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />