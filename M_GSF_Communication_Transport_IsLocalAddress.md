# Transport.IsLocalAddress Method 
 

Determines if an IP address (or DNS name) is a local IP address.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsLocalAddress(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> hostNameOrAddress
)
```

**VB**<br />
``` VB
Public Shared Function IsLocalAddress ( 
	hostNameOrAddress As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsLocalAddress(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ hostNameOrAddress
)
```

**F#**<br />
``` F#
static member IsLocalAddress : 
        hostNameOrAddress : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Transport.IsLocalAddress = function(hostNameOrAddress);
```


#### Parameters
&nbsp;<dl><dt>hostNameOrAddress</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />DNS name or IP address to test.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *hostNameOrAddress* is a local IP address; otherwise `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a></td><td>An error is encountered when resolving *hostNameOrAddress*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*hostNameOrAddress* is an invalid IP address.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>The length of *hostNameOrAddress* is greater than 255 characters.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*hostNameOrAddress* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Communication_Transport">Transport Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />