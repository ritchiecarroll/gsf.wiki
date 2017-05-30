# IConfigurationCellParsingState Interface
 

Represents a protocol independent interface representation of the parsing state of any kind of <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IConfigurationCellParsingState : <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>, 
	<a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**VB**<br />
``` VB
Public Interface IConfigurationCellParsingState
	Inherits <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>, <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**C++**<br />
``` C++
public interface class IConfigurationCellParsingState : <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>, 
	<a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**F#**<br />
``` F#
type IConfigurationCellParsingState =  
    interface
        interface <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>
        interface <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IConfigurationCellParsingState = function();
GSF.PhasorProtocols.IConfigurationCellParsingState.createInterface('GSF.PhasorProtocols.IConfigurationCellParsingState');
```

The IConfigurationCellParsingState type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelCellParsingState_AnalogCount">AnalogCount</a></td><td>
Gets or sets the number of analog elements associated with the <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IConfigurationCellParsingState_CreateNewAnalogDefinition">CreateNewAnalogDefinition</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction(T)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IConfigurationCellParsingState_CreateNewDigitalDefinition">CreateNewDigitalDefinition</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction(T)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IConfigurationCellParsingState_CreateNewFrequencyDefinition">CreateNewFrequencyDefinition</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction(T)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IConfigurationCellParsingState_CreateNewPhasorDefinition">CreateNewPhasorDefinition</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction(T)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelCellParsingState_DigitalCount">DigitalCount</a></td><td>
Gets or sets the number of digital elements associated with the <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelParsingState_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets or sets the length of the associated <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object being parsed from the binary image.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelCellParsingState_PhasorCount">PhasorCount</a></td><td>
Gets or sets the number of phasor elements associated with the <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>.)</td></tr></table>&nbsp;
<a href="#iconfigurationcellparsingstate-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />