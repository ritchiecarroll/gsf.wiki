# UserInfo.Initialize Method 
 

Initializes the <a href="T_GSF_Identity_UserInfo">UserInfo</a> object.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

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

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_GSF_InitializationException">InitializationException</a></td><td>Failed to initialize directory entry for <a href="P_GSF_Identity_UserInfo_LoginID">LoginID</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />