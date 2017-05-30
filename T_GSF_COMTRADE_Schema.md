# Schema Class
 

Represents the schema for a configuration file in the COMTRADE file standard, IEEE Std C37.111-1999.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.COMTRADE.Schema<br />
**Namespace:**&nbsp;<a href="N_GSF_COMTRADE">GSF.COMTRADE</a><br />**Assembly:**&nbsp;GSF.COMTRADE (in GSF.COMTRADE.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class Schema
```

**VB**<br />
``` VB
Public Class Schema
```

**C++**<br />
``` C++
public ref class Schema
```

**F#**<br />
``` F#
type Schema =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.COMTRADE.Schema = function();

Type.createClass(
	'GSF.COMTRADE.Schema');
```

The Schema type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_COMTRADE_Schema__ctor">Schema()</a></td><td>
Creates a new instance of the Schema.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_COMTRADE_Schema__ctor_1">Schema(String)</a></td><td>
Creates a new instance of the Schema from an existing configuration file name.</td></tr></table>&nbsp;
<a href="#schema-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_AnalogChannels">AnalogChannels</a></td><td>
Gets or sets analog channels of this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_BinaryRecordLength">BinaryRecordLength</a></td><td>
Calculates the size of a record, in bytes, when the file type is binary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_DeviceID">DeviceID</a></td><td>
Gets or sets free-form device ID for this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_DigitalChannels">DigitalChannels</a></td><td>
Gets or sets digital channels of this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_DigitalWords">DigitalWords</a></td><td>
Gets the total digital words for given number of digital values when the file type is binary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_FileImage">FileImage</a></td><td>
Gets the file image of this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_FileType">FileType</a></td><td>
Gets or sets file type of this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_NominalFrequency">NominalFrequency</a></td><td>
Gets or sets nominal frequency of this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_SampleRates">SampleRates</a></td><td>
Gets or sets sampling rates of this Schema. A file of phasor data will normally be made using a single sampling rate, so this will usually be 1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_StartTime">StartTime</a></td><td>
Gets or sets start timestamp of this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_StationName">StationName</a></td><td>
Gets or sets free-form station name for this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_TimeFactor">TimeFactor</a></td><td>
Gets or sets the multiplication factor for the time differential (timestamp) field in this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_TotalAnalogChannels">TotalAnalogChannels</a></td><td>
Gets total number of analog channels of this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_TotalChannels">TotalChannels</a></td><td>
Gets total number of analog and digital channels of this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_TotalDigitalChannels">TotalDigitalChannels</a></td><td>
Gets total number of digital channels of this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_TotalSampleRates">TotalSampleRates</a></td><td>
Gets total number of sample rates of this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_TriggerTime">TriggerTime</a></td><td>
Gets or sets trigger timestamp of this Schema.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_COMTRADE_Schema_Version">Version</a></td><td>
Gets or sets version number of the IEEE Std C37.111 used by this Schema.</td></tr></table>&nbsp;
<a href="#schema-class">Back to Top</a>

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
<a href="#schema-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#schema-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_COMTRADE">GSF.COMTRADE Namespace</a><br />