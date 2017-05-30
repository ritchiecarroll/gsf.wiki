# Transport Class
 

Defines helper methods related to IP socket based communications.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Communication.Transport<br />
**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Transport
```

**VB**<br />
``` VB
Public NotInheritable Class Transport
```

**C++**<br />
``` C++
public ref class Transport abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Transport =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Transport = function();

Type.createClass(
	'GSF.Communication.Transport');
```

The Transport type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Transport_CreateEndPoint">CreateEndPoint</a></td><td>
Creates an <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">IPEndPoint</a> for the specified host name and port number.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Transport_CreateSocket">CreateSocket</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> for the specified *port* and *protocol*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Transport_GetDefaultIPStack">GetDefaultIPStack</a></td><td>
Gets the default IP stack for this system.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Transport_GetInterfaceIPStack">GetInterfaceIPStack</a></td><td>
Derives the desired <a href="T_GSF_Communication_IPStack">IPStack</a> from the "interface" setting in the connection string key/value pairs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Transport_IsDestinationReachable">IsDestinationReachable</a></td><td>
Determines if the specified UDP destination is listening for data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Transport_IsIPv6IP">IsIPv6IP</a></td><td>
Determines if the specified *ipAddress* is an IPv6 IP.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Transport_IsLocalAddress">IsLocalAddress</a></td><td>
Determines if an IP address (or DNS name) is a local IP address.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Transport_IsMulticastIP">IsMulticastIP</a></td><td>
Determines if the specified *ipAddress* is a multicast IP.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Transport_IsPortNumberValid">IsPortNumberValid</a></td><td>
Determines whether the specified port is valid.</td></tr></table>&nbsp;
<a href="#transport-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_Transport_EndpointFormatRegex">EndpointFormatRegex</a></td><td>
Regular expression used to validate the format for an endpoint.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_Transport_PortRangeHigh">PortRangeHigh</a></td><td>
Specifies the highest valid port number for a <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_Transport_PortRangeLow">PortRangeLow</a></td><td>
Specifies the lowest valid port number for a <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>.</td></tr></table>&nbsp;
<a href="#transport-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Communication">GSF.Communication Namespace</a><br />