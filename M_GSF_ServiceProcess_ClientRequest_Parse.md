# ClientRequest.Parse Method 
 

Converts <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> to a <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> text
)
```

**VB**<br />
``` VB
Public Shared Function Parse ( 
	text As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>^ Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ text
)
```

**F#**<br />
``` F#
static member Parse : 
        text : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.ServiceProcess.ClientRequest.Parse = function(text);
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Text to be converted to a <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a><br /><a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> object if parsing is successful; otherwise null.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />