# Transport.IsDestinationReachable Method 
 

Determines if the specified UDP destination is listening for data.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsDestinationReachable(
	<a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a> targetIPEndPoint
)
```

**VB**<br />
``` VB
Public Shared Function IsDestinationReachable ( 
	targetIPEndPoint As <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsDestinationReachable(
	<a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a>^ targetIPEndPoint
)
```

**F#**<br />
``` F#
static member IsDestinationReachable : 
        targetIPEndPoint : <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Transport.IsDestinationReachable = function(targetIPEndPoint);
```


#### Parameters
&nbsp;<dl><dt>targetIPEndPoint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">System.Net.IPEndPoint</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a> for the UDP destination to be checked.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the UDP destination is listening for data; otherwise false.

## See Also


#### Reference
<a href="T_GSF_Communication_Transport">Transport Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />