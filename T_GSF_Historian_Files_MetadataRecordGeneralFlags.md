# MetadataRecordGeneralFlags Class
 

Defines general boolean settings for a <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Files.MetadataRecordGeneralFlags<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class MetadataRecordGeneralFlags
```

**VB**<br />
``` VB
Public Class MetadataRecordGeneralFlags
```

**C++**<br />
``` C++
public ref class MetadataRecordGeneralFlags
```

**F#**<br />
``` F#
type MetadataRecordGeneralFlags =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.MetadataRecordGeneralFlags = function();

Type.createClass(
	'GSF.Historian.Files.MetadataRecordGeneralFlags');
```

The MetadataRecordGeneralFlags type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataRecordGeneralFlags__ctor">MetadataRecordGeneralFlags</a></td><td>
Initializes a new instance of the MetadataRecordGeneralFlags class</td></tr></table>&nbsp;
<a href="#metadatarecordgeneralflags-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_AlarmByEmail">AlarmByEmail</a></td><td>
Gets or sets a boolean value that indicates whether email alarm notifications are to be sent for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_AlarmByPager">AlarmByPager</a></td><td>
Gets or sets a boolean value that indicates whether text alarm notifications are to be sent for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_AlarmByPhone">AlarmByPhone</a></td><td>
Gets or sets a boolean value that indicates whether voice alarm notifications are to be sent for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_AlarmEnabled">AlarmEnabled</a></td><td>
Gets or sets a boolean value that indicates whether alarm notifications are enabled for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_AlarmToFile">AlarmToFile</a></td><td>
Gets or sets a boolean value that indicates whether alarm notifications for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> are to be logged to a text file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_Changed">Changed</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> has been modified.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_DataType">DataType</a></td><td>
Gets or sets the <a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_DataType">DataType</a> of archived data for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> is currently enabled for archival of new data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_StepCheck">StepCheck</a></td><td>
Gets or sets a boolean value that indicates whether a "step change" operation is to be performed on incoming time-series data for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_Used">Used</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> is being used (need to be verify).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataRecordGeneralFlags_Value">Value</a></td><td>
Gets or sets the 32-bit integer value used for defining general boolean settings for a <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</td></tr></table>&nbsp;
<a href="#metadatarecordgeneralflags-class">Back to Top</a>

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
<a href="#metadatarecordgeneralflags-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#metadatarecordgeneralflags-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br /><a href="T_GSF_Historian_Files_MetadataRecord">GSF.Historian.Files.MetadataRecord</a><br />