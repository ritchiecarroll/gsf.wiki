# Transport.CreateEndPoint Method 
 

Creates an <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a> for the specified host name and port number.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a> CreateEndPoint(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> hostNameOrAddress,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> port,
	<a href="T_GSF_Communication_IPStack">IPStack</a> stack
)
```

**VB**<br />
``` VB
Public Shared Function CreateEndPoint ( 
	hostNameOrAddress As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	port As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	stack As <a href="T_GSF_Communication_IPStack">IPStack</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a>^ CreateEndPoint(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ hostNameOrAddress, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> port, 
	<a href="T_GSF_Communication_IPStack">IPStack</a> stack
)
```

**F#**<br />
``` F#
static member CreateEndPoint : 
        hostNameOrAddress : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        port : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        stack : <a href="T_GSF_Communication_IPStack">IPStack</a> -> <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Transport.CreateEndPoint = function(hostNameOrAddress, port, stack);
```


#### Parameters
&nbsp;<dl><dt>hostNameOrAddress</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The host name or IP address to resolve.</dd><dt>port</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The port number to be associated with the address.</dd><dt>stack</dt><dd>Type: <a href="T_GSF_Communication_IPStack">GSF.Communication.IPStack</a><br />Desired IP stack to use.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a> object.

## See Also


#### Reference
<a href="T_GSF_Communication_Transport">Transport Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />