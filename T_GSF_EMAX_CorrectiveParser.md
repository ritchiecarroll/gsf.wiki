# CorrectiveParser Class
 

EMAX data file(s) parser that calculates timestamps based on sample rate and attempts to correct inverted values.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.EMAX.CorrectiveParser<br />
**Namespace:**&nbsp;<a href="N_GSF_EMAX">GSF.EMAX</a><br />**Assembly:**&nbsp;GSF.EMAX (in GSF.EMAX.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class CorrectiveParser : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Class CorrectiveParser
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class CorrectiveParser : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type CorrectiveParser =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.EMAX.CorrectiveParser = function();

Type.createClass(
	'GSF.EMAX.CorrectiveParser',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The CorrectiveParser type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EMAX_CorrectiveParser__ctor">CorrectiveParser</a></td><td>
Creates a new instance of the CorrectiveParser class.</td></tr></table>&nbsp;
<a href="#correctiveparser-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_CorrectiveParser_CalculatedTimestamp">CalculatedTimestamp</a></td><td>
Gets calculated timestamp of current record in the timezone of provided IRIG signal.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_CorrectiveParser_CalculatedTimestampAsUtc">CalculatedTimestampAsUtc</a></td><td>
Attempts to get calculated timestamp of current record converted to UTC.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_CorrectiveParser_ControlFile">ControlFile</a></td><td>
Gets or sets associated EMAX control file for this <a href="T_GSF_EMAX_Parser">Parser</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_CorrectiveParser_CorrectedValues">CorrectedValues</a></td><td>
Gets corrected values, which may be inverted based on the difference between the calculated timestamp and the parsed timestamp.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_CorrectiveParser_EventGroups">EventGroups</a></td><td>
Gets event groups for current record.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_CorrectiveParser_FileName">FileName</a></td><td>
Gets or sets EMAX data filename.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_CorrectiveParser_ParsedTimestamp">ParsedTimestamp</a></td><td>
Gets timestamp of current record, parsed from the file, in the timezone of provided IRIG signal.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_CorrectiveParser_ParsedTimestampAsUtc">ParsedTimestampAsUtc</a></td><td>
Attempts to get current timestamp, parsed from the file, converted to UTC.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_EMAX_CorrectiveParser_Values">Values</a></td><td>
Gets values of current record.</td></tr></table>&nbsp;
<a href="#correctiveparser-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EMAX_CorrectiveParser_CloseFiles">CloseFiles</a></td><td>
Closes all EMAX data file streams.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EMAX_CorrectiveParser_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_EMAX_Parser">Parser</a> object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_EMAX_CorrectiveParser_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_EMAX_Parser">Parser</a> object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EMAX_CorrectiveParser_OpenFiles">OpenFiles</a></td><td>
Opens all EMAX data file streams.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_EMAX_CorrectiveParser_ReadNext">ReadNext</a></td><td>
Reads next EMAX record.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#correctiveparser-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#correctiveparser-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_EMAX">GSF.EMAX Namespace</a><br />