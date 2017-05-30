# DataCellParsingState Class
 

Represents the protocol independent common implementation of the parsing state used by any <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelParsingStateBase">GSF.PhasorProtocols.ChannelParsingStateBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelCellParsingStateBase">GSF.PhasorProtocols.ChannelCellParsingStateBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.DataCellParsingState<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class DataCellParsingState : <a href="T_GSF_PhasorProtocols_ChannelCellParsingStateBase">ChannelCellParsingStateBase</a>, 
	<a href="T_GSF_PhasorProtocols_IDataCellParsingState">IDataCellParsingState</a>, <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>, <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**VB**<br />
``` VB
Public Class DataCellParsingState
	Inherits <a href="T_GSF_PhasorProtocols_ChannelCellParsingStateBase">ChannelCellParsingStateBase</a>
	Implements <a href="T_GSF_PhasorProtocols_IDataCellParsingState">IDataCellParsingState</a>, <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>, <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**C++**<br />
``` C++
public ref class DataCellParsingState : public <a href="T_GSF_PhasorProtocols_ChannelCellParsingStateBase">ChannelCellParsingStateBase</a>, 
	<a href="T_GSF_PhasorProtocols_IDataCellParsingState">IDataCellParsingState</a>, <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>, <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
```

**F#**<br />
``` F#
type DataCellParsingState =  
    class
        inherit <a href="T_GSF_PhasorProtocols_ChannelCellParsingStateBase">ChannelCellParsingStateBase</a>
        interface <a href="T_GSF_PhasorProtocols_IDataCellParsingState">IDataCellParsingState</a>
        interface <a href="T_GSF_PhasorProtocols_IChannelCellParsingState">IChannelCellParsingState</a>
        interface <a href="T_GSF_PhasorProtocols_IChannelParsingState">IChannelParsingState</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.DataCellParsingState = function();

Type.createClass(
	'GSF.PhasorProtocols.DataCellParsingState',
	<a href="T_GSF_PhasorProtocols_ChannelCellParsingStateBase">GSF.PhasorProtocols.ChannelCellParsingStateBase</a>,
	<a href="T_GSF_PhasorProtocols_IDataCellParsingState">GSF.PhasorProtocols.IDataCellParsingState</a>,
	<a href="T_GSF_PhasorProtocols_IChannelCellParsingState">GSF.PhasorProtocols.IChannelCellParsingState</a>,
	<a href="T_GSF_PhasorProtocols_IChannelParsingState">GSF.PhasorProtocols.IChannelParsingState</a>);
```

The DataCellParsingState type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_DataCellParsingState__ctor">DataCellParsingState</a></td><td>
Creates a new DataCellParsingState from specified parameters.</td></tr></table>&nbsp;
<a href="#datacellparsingstate-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelCellParsingStateBase_AnalogCount">AnalogCount</a></td><td>
Gets or sets the number of analog elements associated with the <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCellParsingStateBase">ChannelCellParsingStateBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellParsingState_ConfigurationCell">ConfigurationCell</a></td><td>
Gets reference to the <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> associated with the <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> being parsed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellParsingState_CreateNewAnalogValue">CreateNewAnalogValue</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction(TDefinition, TValue)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IAnalogValue">IAnalogValue</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellParsingState_CreateNewDigitalValue">CreateNewDigitalValue</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction(TDefinition, TValue)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellParsingState_CreateNewFrequencyValue">CreateNewFrequencyValue</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction(TDefinition, TValue)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataCellParsingState_CreateNewPhasorValue">CreateNewPhasorValue</a></td><td>
Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction(TDefinition, TValue)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a> objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelCellParsingStateBase_DigitalCount">DigitalCount</a></td><td>
Gets or sets the number of digital elements associated with the <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCellParsingStateBase">ChannelCellParsingStateBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelParsingStateBase_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets or sets the length of the associated <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object being parsed from the binary image.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelParsingStateBase">ChannelParsingStateBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelCellParsingStateBase_PhasorCount">PhasorCount</a></td><td>
Gets or sets the number of phasor elements associated with the <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCellParsingStateBase">ChannelCellParsingStateBase</a>.)</td></tr></table>&nbsp;
<a href="#datacellparsingstate-class">Back to Top</a>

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
<a href="#datacellparsingstate-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#datacellparsingstate-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />