# Common Class
 

Common Macrodyne declarations and functions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PhasorProtocols.Macrodyne.Common<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Common
```

**VB**<br />
``` VB
Public NotInheritable Class Common
```

**C++**<br />
``` C++
public ref class Common abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Common =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.Common = function();

Type.createClass(
	'GSF.PhasorProtocols.Macrodyne.Common');
```

The Common type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_Macrodyne_Common_GetFormatFlagsFromPhasorCount">GetFormatFlagsFromPhasorCount</a></td><td>
Gets set of ONLINE data format flags based on the specified number of phasors.</td></tr></table>&nbsp;
<a href="#common-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_GpsStatusMask">GpsStatusMask</a></td><td>
Macrodyne GPS status mask (from Status 2 byte, bits 3-4).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_GpsSynchronizationBit">GpsSynchronizationBit</a></td><td>
GPS synchronization bit (from Status 2 byte, bits 7): set = last time mark was true / tracking, not set = last time mark was false / not tracking.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_MaximumAnalogValues">MaximumAnalogValues</a></td><td>
Absolute maximum number of possible analog values that could fit into a data frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_MaximumDataLength">MaximumDataLength</a></td><td>
Absolute maximum data length (in bytes) that could fit into any frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_MaximumDigitalValues">MaximumDigitalValues</a></td><td>
Absolute maximum number of possible digital values that could fit into a data frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_MaximumExtendedDataLength">MaximumExtendedDataLength</a></td><td>
Absolute maximum number of bytes of extended data that could fit into a command frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_MaximumPhasorValues">MaximumPhasorValues</a></td><td>
Absolute maximum number of possible phasor values that could fit into a data frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_ReferenceInputPortBit">ReferenceInputPortBit</a></td><td>
Reference input port bit (from Status 2 byte, bits 5): set = port 3, not set = port 4.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_ReferenceOutputPortBit">ReferenceOutputPortBit</a></td><td>
Reference output port bit (from Status 2 byte, bits 6): set = port 2, not set = port 1.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_TriggerReasonMask">TriggerReasonMask</a></td><td>
Macrodyne trigger reason mask (from Status 2 byte, bits 0-2).</td></tr></table>&nbsp;
<a href="#common-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />