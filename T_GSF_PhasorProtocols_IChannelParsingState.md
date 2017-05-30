# IChannelParsingState Interface
 

Represents a protocol independent interface representation of the parsing state used by any kind of <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> data.<br /> This is the base interface implemented by all parsing state classes in the phasor protocols library; it is the root of the parsing state interface hierarchy.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IChannelParsingState
```

**VB**<br />
``` VB
Public Interface IChannelParsingState
```

**C++**<br />
``` C++
public interface class IChannelParsingState
```

**F#**<br />
``` F#
type IChannelParsingState =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IChannelParsingState = function();
GSF.PhasorProtocols.IChannelParsingState.createInterface('GSF.PhasorProtocols.IChannelParsingState');
```

The IChannelParsingState type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelParsingState_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets or sets the length of the associated <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object being parsed from the binary image.</td></tr></table>&nbsp;
<a href="#ichannelparsingstate-interface">Back to Top</a>

## Remarks
Data parsing is very format specific, classes implementing this interface create a common form for parsing state information particular to a data type.

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />