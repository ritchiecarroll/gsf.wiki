# IDataFrameParsingState Interface
 

Represents a protocol independent interface representation of the parsing state of a <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IDataFrameParsingState : <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a><<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>>, 
	<a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**VB**<br />
``` VB
Public Interface IDataFrameParsingState
	Inherits <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a>(Of <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>), <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**C++**<br />
``` C++
public interface class IDataFrameParsingState : <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a><<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>^>, 
	<a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**F#**<br />
``` F#
type IDataFrameParsingState =  
    interface
        interface <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a><<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>>
        interface <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IDataFrameParsingState = function();
GSF.PhasorProtocols.IDataFrameParsingState.createInterface('GSF.PhasorProtocols.IDataFrameParsingState');
```

The IDataFrameParsingState type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelFrameParsingState_1_CellCount">CellCount</a></td><td>
Gets or sets number of cells that are expected in associated <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IDataFrameParsingState_ConfigurationFrame">ConfigurationFrame</a></td><td>
Gets reference to the <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> associated with the <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> being parsed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelFrameParsingState_1_CreateNewCell">CreateNewCell</a></td><td>
Gets reference to delegate used to create a new <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelParsingState_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets or sets the length of the associated <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object being parsed from the binary image.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelFrameParsingState_1_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelFrameParsingState_1_ValidateCheckSum">ValidateCheckSum</a></td><td>
Gets or sets flag that determines if frame's check-sum should be validated.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState(T)</a>.)</td></tr></table>&nbsp;
<a href="#idataframeparsingstate-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />