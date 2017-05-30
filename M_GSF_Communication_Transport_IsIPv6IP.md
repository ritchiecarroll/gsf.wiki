# Transport.IsIPv6IP Method 
 

Determines if the specified *ipAddress* is an IPv6 IP.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsIPv6IP(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ipAddress
)
```

**VB**<br />
``` VB
Public Shared Function IsIPv6IP ( 
	ipAddress As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsIPv6IP(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ipAddress
)
```

**F#**<br />
``` F#
static member IsIPv6IP : 
        ipAddress : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Transport.IsIPv6IP = function(ipAddress);
```


#### Parameters
&nbsp;<dl><dt>ipAddress</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />IP address to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the *ipAddress* is IPv6 IP; otherwise false.

## See Also


#### Reference
<a href="T_GSF_Communication_Transport">Transport Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />