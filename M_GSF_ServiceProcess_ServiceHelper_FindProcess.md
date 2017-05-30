# ServiceHelper.FindProcess Method 
 

Returns the <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> for the specified *processName*.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> FindProcess(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> processName
)
```

**VB**<br />
``` VB
Public Function FindProcess ( 
	processName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a>^ FindProcess(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ processName
)
```

**F#**<br />
``` F#
member FindProcess : 
        processName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> 

```

**JavaScript**<br />
``` JavaScript
function FindProcess(processName);
```


#### Parameters
&nbsp;<dl><dt>processName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a><br /><a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> object if found; otherwise null.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />