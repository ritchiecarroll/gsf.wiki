# ClientIdentificationMode Enumeration
 

Defines modes by which the UDP server will identify its clients when receiving messages.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum ClientIdentificationMode
```

**VB**<br />
``` VB
Public Enumeration ClientIdentificationMode
```

**C++**<br />
``` C++
public enum class ClientIdentificationMode
```

**F#**<br />
``` F#
type ClientIdentificationMode
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.ClientIdentificationMode = function();
GSF.Communication.ClientIdentificationMode.createEnum('GSF.Communication.ClientIdentificationMode', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Communication.ClientIdentificationMode.IP">**IP**</td><td>0</td><td>Identify clients by their IP address.</td></tr><tr><td /><td target="F:GSF.Communication.ClientIdentificationMode.Port">**Port**</td><td>1</td><td>Identify clients by the port they are bound to.</td></tr><tr><td /><td target="F:GSF.Communication.ClientIdentificationMode.EndPoint">**EndPoint**</td><td>2</td><td>Identify clients by both their IP address and the port they are bound to.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Communication">GSF.Communication Namespace</a><br />