# ServiceInstallerEx.DefineRecoverAction Method 
 

Defines a new recover action to be performed upon service failure.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void DefineRecoverAction(
	<a href="T_GSF_ServiceProcess_RecoverAction">RecoverAction</a> recoverAction,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> delay
)
```

**VB**<br />
``` VB
Public Sub DefineRecoverAction ( 
	recoverAction As <a href="T_GSF_ServiceProcess_RecoverAction">RecoverAction</a>,
	delay As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void DefineRecoverAction(
	<a href="T_GSF_ServiceProcess_RecoverAction">RecoverAction</a> recoverAction, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> delay
)
```

**F#**<br />
``` F#
member DefineRecoverAction : 
        recoverAction : <a href="T_GSF_ServiceProcess_RecoverAction">RecoverAction</a> * 
        delay : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function DefineRecoverAction(recoverAction, delay);
```


#### Parameters
&nbsp;<dl><dt>recoverAction</dt><dd>Type: <a href="T_GSF_ServiceProcess_RecoverAction">GSF.ServiceProcess.RecoverAction</a><br /><a href="T_GSF_ServiceProcess_RecoverAction">RecoverAction</a> to execute upon service failure.</dd><dt>delay</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The time to wait before performing the specified *recoverAction*, in milliseconds.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceInstallerEx">ServiceInstallerEx Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />