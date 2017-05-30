# Common Class
 

Common constants, functions and extensions for phasor classes.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PhasorProtocols.Common<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Common
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class Common
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class Common abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type Common =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Common = function();

Type.createClass(
	'GSF.PhasorProtocols.Common');
```

The Common type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_Common_CopyImage">CopyImage(ISupportBinaryImage, Byte[], Int32)</a></td><td>
This is a common optimized block copy function for any kind of data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_Common_CopyImage_1">CopyImage(Byte[], Byte[], Int32, Int32)</a></td><td>
This is a common optimized block copy function for binary data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_Common_DeserializeConfigurationFrame">DeserializeConfigurationFrame(Stream)</a></td><td>
Deserializes a configuration frame from an XML stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_Common_DeserializeConfigurationFrame_1">DeserializeConfigurationFrame(String)</a></td><td>
Deserializes a configuration frame from an XML file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_Common_GetFormattedProtocolName">GetFormattedProtocolName</a></td><td>
Returns display friendly protocol name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_Common_GetValidLabel">GetValidLabel</a></td><td>
Removes control characters and null from a string.</td></tr></table>&nbsp;
<a href="#common-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Common_SyncByte">SyncByte</a></td><td>
Typical data stream synchronization byte.</td></tr></table>&nbsp;
<a href="#common-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />