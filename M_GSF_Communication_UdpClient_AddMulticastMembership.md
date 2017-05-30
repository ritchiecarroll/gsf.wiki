# UdpClient.AddMulticastMembership Method 
 

Adds a multicast membership to the UDP socket.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddMulticastMembership(
	<a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a> serverAddress,
	<a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a> sourceAddress
)
```

**VB**<br />
``` VB
Public Sub AddMulticastMembership ( 
	serverAddress As <a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a>,
	sourceAddress As <a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a>
)
```

**C++**<br />
``` C++
public:
void AddMulticastMembership(
	<a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a>^ serverAddress, 
	<a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a>^ sourceAddress
)
```

**F#**<br />
``` F#
member AddMulticastMembership : 
        serverAddress : <a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a> * 
        sourceAddress : <a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">IPAddress</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddMulticastMembership(serverAddress, sourceAddress);
```


#### Parameters
&nbsp;<dl><dt>serverAddress</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">System.Net.IPAddress</a><br />Multicast address to join.</dd><dt>sourceAddress</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s128tyf6" target="_blank">System.Net.IPAddress</a><br />Address which defines the source of the data or null if the membership is not source-specific.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_UdpClient">UdpClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />