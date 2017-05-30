# IChannelFrameParsingState(*T*) Interface
 

Represents a protocol independent interface representation of the parsing state of any kind of <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IChannelFrameParsingState<T> : <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
where T : <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>

```

**VB**<br />
``` VB
Public Interface IChannelFrameParsingState(Of T As <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>)
	Inherits <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**C++**<br />
``` C++
generic<typename T>
where T : <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>
public interface class IChannelFrameParsingState : <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**F#**<br />
``` F#
type IChannelFrameParsingState<'T when 'T : <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>> =  
    interface
        interface <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Specific <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> type that the IChannelFrameParsingState(T) references.</dd></dl>&nbsp;
The IChannelFrameParsingState(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelFrameParsingState_1_CellCount">CellCount</a></td><td>
Gets or sets number of cells that are expected in associated <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> being parsed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelFrameParsingState_1_CreateNewCell">CreateNewCell</a></td><td>
Gets reference to delegate used to create a new <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelParsingState_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets or sets the length of the associated <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object being parsed from the binary image.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelFrameParsingState_1_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelFrameParsingState_1_ValidateCheckSum">ValidateCheckSum</a></td><td>
Gets or sets flag that determines if frame's check-sum should be validated.</td></tr></table>&nbsp;
<a href="#ichannelframeparsingstate(*t*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />