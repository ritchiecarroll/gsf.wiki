# ZeroMQServer.Start Method 
 

Starts the <a href="T_GSF_Communication_ZeroMQServer">ZeroMQServer</a> synchronously and begins accepting client connections asynchronously.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void Start()
```

**VB**<br />
``` VB
Public Overrides Sub Start
```

**C++**<br />
``` C++
public:
virtual void Start() override
```

**F#**<br />
``` F#
abstract Start : unit -> unit 
override Start : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Start();
```


#### Implements
<a href="M_GSF_Communication_IServer_Start">IServer.Start()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Attempt is made to Start() the <a href="T_GSF_Communication_ZeroMQServer">ZeroMQServer</a> when it is running.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Communication_ZeroMQServer">ZeroMQServer Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />