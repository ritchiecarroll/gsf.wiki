# Payload Class
 

A helper class containing methods for manipulation of payload.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Communication.Payload<br />
**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Payload
```

**VB**<br />
``` VB
Public NotInheritable Class Payload
```

**C++**<br />
``` C++
public ref class Payload abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Payload =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Payload = function();

Type.createClass(
	'GSF.Communication.Payload');
```

The Payload type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Payload_AddHeader">AddHeader</a></td><td>
Adds header containing the *marker* to the payload in the *buffer* for "Payload-Aware" transmission.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Payload_ExtractLength">ExtractLength</a></td><td>
Determines the length of a payload in a "Payload-Aware" transmission from the payload header information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Communication_Payload_HasHeader">HasHeader</a></td><td>
Determines whether or not the *buffer* contains the header information of a "Payload-Aware" transmission.</td></tr></table>&nbsp;
<a href="#payload-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_Payload_DefaultMarker">DefaultMarker</a></td><td>
Default byte sequence used to mark the beginning of the payload in a "Payload-Aware" transmissions.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Communication_Payload_LengthSegment">LengthSegment</a></td><td>
Specifies the length of the segment in a "Payload-Aware" transmission that contains the payload length.</td></tr></table>&nbsp;
<a href="#payload-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Communication">GSF.Communication Namespace</a><br />