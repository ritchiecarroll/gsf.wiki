# ObservationRecord Class
 

Represents an observation record in a PQDIF file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PQDIF.Logical.ObservationRecord<br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ObservationRecord
```

**VB**<br />
``` VB
Public Class ObservationRecord
```

**C++**<br />
``` C++
public ref class ObservationRecord
```

**F#**<br />
``` F#
type ObservationRecord =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.ObservationRecord = function();

Type.createClass(
	'GSF.PQDIF.Logical.ObservationRecord');
```

The ObservationRecord type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ObservationRecord_ChannelInstances">ChannelInstances</a></td><td>
Gets the channel instances in this observation record.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ObservationRecord_DataSource">DataSource</a></td><td>
Gets the data source record that defines the channels in this observation record.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ObservationRecord_Name">Name</a></td><td>
Gets the name of the observation record.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ObservationRecord_PhysicalRecord">PhysicalRecord</a></td><td>
Gets the physical structure of the observation record.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ObservationRecord_Settings">Settings</a></td><td>
Gets the monitor settings record that defines the settings to be applied to this observation record.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ObservationRecord_StartTime">StartTime</a></td><td>
Gets the starting time of the data in the observation record.</td></tr></table>&nbsp;
<a href="#observationrecord-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ObservationRecord_AddNewChannelInstance">AddNewChannelInstance</a></td><td>
Adds a new channel instance to the collection of channel instances in this observation record.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PQDIF_Logical_ObservationRecord_CreateObservationRecord">CreateObservationRecord</a></td><td>
Creates a new observation record from the given physical record if the physical record is of type observation. Returns null if it is not.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ObservationRecord_Remove">Remove</a></td><td>
Removes the given channel instance from the collection of channel instances.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#observationrecord-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ObservationRecord_ChannelInstancesTag">ChannelInstancesTag</a></td><td>
Tag that identifies the channel instances collection.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ObservationRecord_ObservationNameTag">ObservationNameTag</a></td><td>
Tag that identifies the name of the observation record.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ObservationRecord_OneChannelInstanceTag">OneChannelInstanceTag</a></td><td>
Tag that identifies a single channel instance in the collection.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ObservationRecord_TimeCreateTag">TimeCreateTag</a></td><td>
Tag that identifies the time that the observation record was created.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ObservationRecord_TimeStartTag">TimeStartTag</a></td><td>
Tag that identifies the start time of the data in the observation record.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ObservationRecord_TriggerMethodTag">TriggerMethodTag</a></td><td>
Tag that identifies the type of trigger that caused the observation.</td></tr></table>&nbsp;
<a href="#observationrecord-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#observationrecord-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />