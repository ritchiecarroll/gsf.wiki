# ChannelInstance Class
 

Represents a channel instance in a PQDIF file. A channel instance resides in an <a href="P_GSF_PQDIF_Logical_ChannelInstance_ObservationRecord">ObservationRecord</a>, and is defined by a <a href="T_GSF_PQDIF_Logical_ChannelDefinition">ChannelDefinition</a> inside the observation record's <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PQDIF.Logical.ChannelInstance<br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ChannelInstance : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ChannelInstance>
```

**VB**<br />
``` VB
Public Class ChannelInstance
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of ChannelInstance)
```

**C++**<br />
``` C++
public ref class ChannelInstance : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ChannelInstance^>
```

**F#**<br />
``` F#
type ChannelInstance =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ChannelInstance>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.ChannelInstance = function();

Type.createClass(
	'GSF.PQDIF.Logical.ChannelInstance',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>);
```

The ChannelInstance type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelInstance__ctor">ChannelInstance</a></td><td>
Creates a new instance of the ChannelInstance class.</td></tr></table>&nbsp;
<a href="#channelinstance-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelInstance_ChannelDefinitionIndex">ChannelDefinitionIndex</a></td><td>
Gets the index of the <a href="T_GSF_PQDIF_Logical_ChannelDefinition">ChannelDefinition</a> which defines the channel instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelInstance_ChannelGroupID">ChannelGroupID</a></td><td>
Gets the identifier for the harmonic or interharmonic group represented by this channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelInstance_CrossTriggerDeviceName">CrossTriggerDeviceName</a></td><td>
Gets the name of the device involved in an external cross trigger scenario.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelInstance_Definition">Definition</a></td><td>
Gets the channel definition which defines the channel instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelInstance_ObservationRecord">ObservationRecord</a></td><td>
Gets the observation record in which the channel instance resides.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelInstance_PhysicalStructure">PhysicalStructure</a></td><td>
Gets the physical structure of the channel instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelInstance_SeriesInstances">SeriesInstances</a></td><td>
Gets the series instances contained in this channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelInstance_Setting">Setting</a></td><td>
Gets the channel setting which defines the instrument settings for the channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelInstance_TriggerModuleName">TriggerModuleName</a></td><td>
Gets the name of the of a device specific code or hardware module, algorithm, or rule not necessarily channel based that cause this channel to be recorded.</td></tr></table>&nbsp;
<a href="#channelinstance-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelInstance_AddNewSeriesInstance">AddNewSeriesInstance</a></td><td>
Adds a new series instance to the collection of series instances in this channel instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelInstance_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified ChannelInstance is equal to the current ChannelInstance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelInstance_Equals">Equals(ChannelInstance)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelInstance_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelInstance_Remove">Remove</a></td><td>
Removes the given series instance from the collection of series instances.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#channelinstance-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelInstance_ChannelGroupIDTag">ChannelGroupIDTag</a></td><td>
Tag that identifies the channel group ID.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelInstance_ChannelTriggerModuleNameTag">ChannelTriggerModuleNameTag</a></td><td>
Tag that identifies the channel trigger module name.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelInstance_CrossTriggerDeviceNameTag">CrossTriggerDeviceNameTag</a></td><td>
Tag that identifies the cross trigger device name.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelInstance_OneSeriesInstanceTag">OneSeriesInstanceTag</a></td><td>
Tag that identifies a single series instance in the collection.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelInstance_SeriesInstancesTag">SeriesInstancesTag</a></td><td>
Tag that identifies the series instances collection.</td></tr></table>&nbsp;
<a href="#channelinstance-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#channelinstance-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />