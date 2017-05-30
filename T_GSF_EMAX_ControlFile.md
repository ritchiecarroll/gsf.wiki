# ControlFile Class
 

Represents an EMAX control file (i.e., a .CTL file).


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.EMAX.ControlFile<br />
**Namespace:**&nbsp;<a href="N_GSF_EMAX">GSF.EMAX</a><br />**Assembly:**&nbsp;GSF.EMAX (in GSF.EMAX.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ControlFile
```

**VB**<br />
``` VB
Public Class ControlFile
```

**C++**<br />
``` C++
public ref class ControlFile
```

**F#**<br />
``` F#
type ControlFile =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.EMAX.ControlFile = function();

Type.createClass(
	'GSF.EMAX.ControlFile');
```

The ControlFile type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EMAX_ControlFile__ctor">ControlFile()</a></td><td>
Creates a new ControlFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EMAX_ControlFile__ctor_1">ControlFile(String)</a></td><td>
Creates a new ControlFile for the specified *fileName* and attempts to parse.</td></tr></table>&nbsp;
<a href="#controlfile-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_ControlFile_AnalogChannelCount">AnalogChannelCount</a></td><td>
Gets the analog channel count for the ControlFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_ControlFile_ConfiguredAnalogChannels">ConfiguredAnalogChannels</a></td><td>
Gets configured analog channels.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_ControlFile_ConfiguredDigitalChannels">ConfiguredDigitalChannels</a></td><td>
Gets the digital channel count for the ControlFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_ControlFile_EventGroupCount">EventGroupCount</a></td><td>
Gets the event group count for the ControlFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_ControlFile_ParsedFailures">ParsedFailures</a></td><td>
Gets <a href="T_GSF_EMAX_StructureType">StructureType</a> instances that failed to parse.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_ControlFile_ParsedSuccesses">ParsedSuccesses</a></td><td>
Gets <a href="T_GSF_EMAX_StructureType">StructureType</a> instances that were parsed successfully.</td></tr></table>&nbsp;
<a href="#controlfile-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EMAX_ControlFile_Parse">Parse</a></td><td>
Parses the ControlFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#controlfile-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_AnalogChannelSettings">AnalogChannelSettings</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_AnalogEventResults">AnalogEventResults</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_AnalogGroup">AnalogGroup</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_AnalogSelection">AnalogSelection</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_BoardAnalogEventChannels">BoardAnalogEventChannels</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_BreakerTripTimes">BreakerTripTimes</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_DataSize">DataSize</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_EventChannelSettings">EventChannelSettings</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_EventDisplay">EventDisplay</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_EventGroup">EventGroup</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_EventGroupSelection">EventGroupSelection</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_FaultLocations">FaultLocations</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_FileName">FileName</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_FileStructures">FileStructures</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_Header">Header</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_IdentityString">IdentityString</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_LineConstants">LineConstants</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_LineNames">LineNames</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_PhasorGroups">PhasorGroups</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_PowerRecord">PowerRecord</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_ScalingFactors">ScalingFactors</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_SensorResults">SensorResults</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_SequenceChannels">SequenceChannels</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_SystemParameters">SystemParameters</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_EMAX_ControlFile_SystemSettings">SystemSettings</a></td><td /></tr></table>&nbsp;
<a href="#controlfile-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#controlfile-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_EMAX">GSF.EMAX Namespace</a><br />