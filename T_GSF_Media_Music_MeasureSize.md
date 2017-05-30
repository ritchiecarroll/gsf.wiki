# MeasureSize Class
 

Defines the size of a musical measure as the number of beats per note value.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Media.Music.MeasureSize<br />
**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class MeasureSize
```

**VB**<br />
``` VB
Public Class MeasureSize
```

**C++**<br />
``` C++
public ref class MeasureSize
```

**F#**<br />
``` F#
type MeasureSize =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.MeasureSize = function();

Type.createClass(
	'GSF.Media.Music.MeasureSize');
```

The MeasureSize type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_MeasureSize__ctor">MeasureSize(Int32, NoteValue)</a></td><td>
Creates a new musical measure defined as the number of beats per note value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_MeasureSize__ctor_1">MeasureSize(Int32, NoteValueBritish)</a></td><td>
Creates a new musical measure defined as the number of beats per note value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_MeasureSize__ctor_2">MeasureSize(Int32, Double)</a></td><td>
Creates a new musical measure defined as the number of beats per note value.</td></tr></table>&nbsp;
<a href="#measuresize-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_MeasureSize_Beats">Beats</a></td><td>
Gets or sets the number of beats per measure.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_MeasureSize_NamedNoteValue">NamedNoteValue</a></td><td>
Get or sets the note value, expressed in American form, representing the basic pulse of the music.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_MeasureSize_NamedNoteValueBritish">NamedNoteValueBritish</a></td><td>
Get or sets the note value, expressed in British form, representing the basic pulse of the music.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_MeasureSize_NoteValue">NoteValue</a></td><td>
Get or sets the relative note value representing the basic pulse of the music.</td></tr></table>&nbsp;
<a href="#measuresize-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_MeasureSize_ValidateNoteValueAtBeat_2">ValidateNoteValueAtBeat(Double, Int32)</a></td><td>
Validates that given note value will fit within this MeasureSize for specified beat.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_MeasureSize_ValidateNoteValueAtBeat">ValidateNoteValueAtBeat(NoteValue, Int32, Int32)</a></td><td>
Validates that given note value will fit within this MeasureSize for specified beat.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_MeasureSize_ValidateNoteValueAtBeat_1">ValidateNoteValueAtBeat(NoteValueBritish, Int32, Int32)</a></td><td>
Validates that given note value will fit within this MeasureSize for specified beat.</td></tr></table>&nbsp;
<a href="#measuresize-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#measuresize-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />