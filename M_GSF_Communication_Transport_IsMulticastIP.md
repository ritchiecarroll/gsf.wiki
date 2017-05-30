# Transport.IsMulticastIP Method 
 

Determines if the specified *ipAddress* is a multicast IP.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsMulticastIP(
	<a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a> ipAddress
)
```

**VB**<br />
``` VB
Public Shared Function IsMulticastIP ( 
	ipAddress As <a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsMulticastIP(
	<a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a>^ ipAddress
)
```

**F#**<br />
``` F#
static member IsMulticastIP : 
        ipAddress : <a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Transport.IsMulticastIP = function(ipAddress);
```


#### Parameters
&nbsp;<dl><dt>ipAddress</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">System.Net.IPAddress</a><br />IP address to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the *ipAddress* is multicast IP; otherwise false.

## See Also


#### Reference
<a href="T_GSF_Communication_Transport">Transport Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />