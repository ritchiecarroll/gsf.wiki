# ServiceInstallerEx.FailResetPeriod Property 
 

Sets the time after which to reset the failure count to zero if there are no failures, in seconds. Specify <a href="http://msdn2.microsoft.com/en-us/library/65fh19xy" target="_blank">Infinite</a> to indicate that this value should never be reset.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> FailResetPeriod { set; }
```

**VB**<br />
``` VB
Public WriteOnly Property FailResetPeriod As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> FailResetPeriod {
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member FailResetPeriod : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with set

```

**JavaScript**<br />
``` JavaScript
function set_FailResetPeriod(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceInstallerEx">ServiceInstallerEx Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />