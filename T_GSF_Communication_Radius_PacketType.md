# PacketType Enumeration
 

Specifies the type of the <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>.

**Namespace:**&nbsp;<a href="N_GSF_Communication_Radius">GSF.Communication.Radius</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum PacketType
```

**VB**<br />
``` VB
Public Enumeration PacketType
```

**C++**<br />
``` C++
public enum class PacketType
```

**F#**<br />
``` F#
type PacketType
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Radius.PacketType = function();
GSF.Communication.Radius.PacketType.createEnum('GSF.Communication.Radius.PacketType', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.AccessRequest">**AccessRequest**</td><td>1</td><td>Packet sent to a RADIUS server for verification of credentials.</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.AccessAccept">**AccessAccept**</td><td>2</td><td>Packet sent by a RADIUS server when credential verification is successful.</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.AccessReject">**AccessReject**</td><td>3</td><td>Packet sent by a RADIUS server when credential verification is unsuccessful.</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.AccountingRequest">**AccountingRequest**</td><td>4</td><td>Not used. No description available. [RFC 2882]</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.AccountingResponse">**AccountingResponse**</td><td>5</td><td>Not used. No description available. [RFC 2882]</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.AccountingStatus">**AccountingStatus**</td><td>6</td><td>Not used. No description available. [RFC 2882]</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.PasswordRequest">**PasswordRequest**</td><td>7</td><td>Not used. No description available. [RFC 2882]</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.PasswordAccept">**PasswordAccept**</td><td>8</td><td>Not used. No description available. [RFC 2882]</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.PasswordReject">**PasswordReject**</td><td>9</td><td>Not used. No description available. [RFC 2882]</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.AccountingMessage">**AccountingMessage**</td><td>10</td><td>Not used. No description available. [RFC 2882]</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.AccessChallenge">**AccessChallenge**</td><td>11</td><td>Packet sent by a RADIUS server when further information is needed for credential verification.</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.StatuServer">**StatuServer**</td><td>12</td><td>Not used. No description available. [RFC 2882]</td></tr><tr><td /><td target="F:GSF.Communication.Radius.PacketType.StatusClient">**StatusClient**</td><td>13</td><td>Not used. No description available. [RFC 2882]</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Communication_Radius">GSF.Communication.Radius Namespace</a><br />