# MonitorSettingsRecord Class
 

Represents a monitor settings record in a PQDIF file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PQDIF.Logical.MonitorSettingsRecord<br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class MonitorSettingsRecord
```

**VB**<br />
``` VB
Public Class MonitorSettingsRecord
```

**C++**<br />
``` C++
public ref class MonitorSettingsRecord
```

**F#**<br />
``` F#
type MonitorSettingsRecord =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.MonitorSettingsRecord = function();

Type.createClass(
	'GSF.PQDIF.Logical.MonitorSettingsRecord');
```

The MonitorSettingsRecord type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_MonitorSettingsRecord_ChannelSettings">ChannelSettings</a></td><td>
Gets or sets the settings for the channels defined in the data source.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_MonitorSettingsRecord_Effective">Effective</a></td><td>
Gets or sets the date time at which these settings become effective.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_MonitorSettingsRecord_NominalFrequency">NominalFrequency</a></td><td>
Gets or sets nominal frequency.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_MonitorSettingsRecord_PhysicalRecord">PhysicalRecord</a></td><td>
Gets the physical record of the monitor settings record.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_MonitorSettingsRecord_TimeInstalled">TimeInstalled</a></td><td>
Gets or sets the time at which the settings were installed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_MonitorSettingsRecord_UseCalibration">UseCalibration</a></td><td>
Gets or sets the flag that determines whether the calibration settings need to be applied before using the values recorded by this monitor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_MonitorSettingsRecord_UseTransducer">UseTransducer</a></td><td>
Gets or sets the flag that determines whether the transducer ratio needs to be applied before using the values recorded by this monitor.</td></tr></table>&nbsp;
<a href="#monitorsettingsrecord-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_MonitorSettingsRecord_AddNewChannelSetting">AddNewChannelSetting</a></td><td>
Adds a new channel setting to the collection of channel settings in this monitor settings record.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PQDIF_Logical_MonitorSettingsRecord_CreateMonitorSettingsRecord">CreateMonitorSettingsRecord</a></td><td>
Creates a new monitor settings record from the given physical record if the physical record is of type monitor settings. Returns null if it is not.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_MonitorSettingsRecord_Remove">Remove</a></td><td>
Removes the given channel setting from the collection of channel settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#monitorsettingsrecord-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_MonitorSettingsRecord_ChannelSettingsArrayTag">ChannelSettingsArrayTag</a></td><td>
Tag that identifies the collection of channel settings.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_MonitorSettingsRecord_EffectiveTag">EffectiveTag</a></td><td>
Tag that identifies the time that these settings become effective.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_MonitorSettingsRecord_NominalFrequencyTag">NominalFrequencyTag</a></td><td>
Tag that identifies the nominal frequency.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_MonitorSettingsRecord_OneChannelSettingTag">OneChannelSettingTag</a></td><td>
Tag that identifies one channel setting in the collection.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_MonitorSettingsRecord_TimeInstalledTag">TimeInstalledTag</a></td><td>
Tag that identifies the install time.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_MonitorSettingsRecord_UseCalibrationTag">UseCalibrationTag</a></td><td>
Tag that identifies the flag which determines whether to apply calibration to the series.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_MonitorSettingsRecord_UseTransducerTag">UseTransducerTag</a></td><td>
Tag that identifies the flag which determines whether to apply transducer adjustments to the series.</td></tr></table>&nbsp;
<a href="#monitorsettingsrecord-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#monitorsettingsrecord-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />