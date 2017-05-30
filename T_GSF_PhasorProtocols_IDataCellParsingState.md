# IDataCellParsingState Interface
 

Represents a protocol independent interface representation of the parsing state of any kind of <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IDataCellParsingState : <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>, 
	<a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**VB**<br />
``` VB
Public Interface IDataCellParsingState
	Inherits <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>, <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**C++**<br />
``` C++
public interface class IDataCellParsingState : <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>, 
	<a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**F#**<br />
``` F#
type IDataCellParsingState =  
    interface
        interface <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>
        interface <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IDataCellParsingState = function();
GSF.PhasorProtocols.IDataCellParsingState.createInterface('GSF.PhasorProtocols.IDataCellParsingState');
```

The IDataCellParsingState type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelCellParsingState_AnalogCount">AnalogCount</a></td><td>
Gets or sets the number of analog elements associated with the <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IDataCellParsingState_ConfigurationCell">ConfigurationCell</a></td><td>
Gets reference to the <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> associated with the <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> being parsed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IDataCellParsingState_CreateNewAnalogValue">CreateNewAnalogValue</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction(TDefinition, TValue)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IAnalogValue">IAnalogValue</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IDataCellParsingState_CreateNewDigitalValue">CreateNewDigitalValue</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction(TDefinition, TValue)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IDataCellParsingState_CreateNewFrequencyValue">CreateNewFrequencyValue</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction(TDefinition, TValue)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IDataCellParsingState_CreateNewPhasorValue">CreateNewPhasorValue</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction(TDefinition, TValue)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelCellParsingState_DigitalCount">DigitalCount</a></td><td>
Gets or sets the number of digital elements associated with the <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelParsingState_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets or sets the length of the associated <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object being parsed from the binary image.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IChannelCellParsingState_PhasorCount">PhasorCount</a></td><td>
Gets or sets the number of phasor elements associated with the <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>.)</td></tr></table>&nbsp;
<a href="#idatacellparsingstate-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />