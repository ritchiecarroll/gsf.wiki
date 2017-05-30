# ConfigurationFrameParsingState Class
 

Represents the protocol independent common implementation of the parsing state used by any <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelParsingStateBase">GSF.PhasorProtocols.ChannelParsingStateBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">GSF.PhasorProtocols.ChannelFrameParsingStateBase</a>(<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.ConfigurationFrameParsingState<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrameParsingState">GSF.PhasorProtocols.BPAPDCstream.ConfigurationFrameParsingState</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrameParsingState">GSF.PhasorProtocols.Macrodyne.ConfigurationFrameParsingState</a><br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ConfigurationFrameParsingState : <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>>, 
	<a href="T_GSF_PhasorProtocols_IConfigurationFrameParsingState">IConfigurationFrameParsingState</a>, <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>>, <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**VB**<br />
``` VB
Public Class ConfigurationFrameParsingState
	Inherits <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase</a>(Of <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>)
	Implements <a href="T_GSF_PhasorProtocols_IConfigurationFrameParsingState">IConfigurationFrameParsingState</a>, <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a>(Of <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>), 
	<a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**C++**<br />
``` C++
public ref class ConfigurationFrameParsingState : public <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^>, 
	<a href="T_GSF_PhasorProtocols_IConfigurationFrameParsingState">IConfigurationFrameParsingState</a>, <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^>, <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**F#**<br />
``` F#
type ConfigurationFrameParsingState =  
    class
        inherit <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>>
        interface <a href="T_GSF_PhasorProtocols_IConfigurationFrameParsingState">IConfigurationFrameParsingState</a>
        interface <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>>
        interface <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.ConfigurationFrameParsingState = function();

Type.createClass(
	'GSF.PhasorProtocols.ConfigurationFrameParsingState',
	<a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">GSF.PhasorProtocols.ChannelFrameParsingStateBase`1</a>,
	<a href="T_GSF_PhasorProtocols_IConfigurationFrameParsingState">GSF.PhasorProtocols.IConfigurationFrameParsingState</a>,
	<a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">GSF.PhasorProtocols.IChannelFrameParsingState`1</a>,
	<a href="T_GSF_PhasorProtocols_IChannelParsingState">GSF.PhasorProtocols.IChannelParsingState</a>);
```

The ConfigurationFrameParsingState type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationFrameParsingState__ctor">ConfigurationFrameParsingState(Int32, CreateNewCellFunction(IConfigurationCell), Boolean, Boolean)</a></td><td>
Creates a new ConfigurationFrameParsingState from specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ConfigurationFrameParsingState__ctor_1">ConfigurationFrameParsingState(Int32, CreateNewCellFunction(IConfigurationCell), Boolean, Boolean, Int32)</a></td><td>
Creates a new ConfigurationFrameParsingState from specified parameters.</td></tr></table>&nbsp;
<a href="#configurationframeparsingstate-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_CellCount">CellCount</a></td><td>
Gets or sets number of cells that are expected in associated <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_CreateNewCell">CreateNewCell</a></td><td>
Gets reference to delegate used to create a new <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelParsingStateBase_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets or sets the length of the associated <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object being parsed from the binary image.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelParsingStateBase">ChannelParsingStateBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_ValidateCheckSum">ValidateCheckSum</a></td><td>
Gets or sets flag that determines if frame's check-sum should be validated.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr></table>&nbsp;
<a href="#configurationframeparsingstate-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#configurationframeparsingstate-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#configurationframeparsingstate-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />