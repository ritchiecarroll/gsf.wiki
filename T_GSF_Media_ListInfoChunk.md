# ListInfoChunk Class
 

Represents the list info chunk in a WAVE media format file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Media_RiffChunk">GSF.Media.RiffChunk</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Media.ListInfoChunk<br />
**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ListInfoChunk : <a href="T_GSF_Media_RiffChunk">RiffChunk</a>
```

**VB**<br />
``` VB
Public Class ListInfoChunk
	Inherits <a href="T_GSF_Media_RiffChunk">RiffChunk</a>
```

**C++**<br />
``` C++
public ref class ListInfoChunk : public <a href="T_GSF_Media_RiffChunk">RiffChunk</a>
```

**F#**<br />
``` F#
type ListInfoChunk =  
    class
        inherit <a href="T_GSF_Media_RiffChunk">RiffChunk</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Media.ListInfoChunk = function();

Type.createClass(
	'GSF.Media.ListInfoChunk',
	<a href="T_GSF_Media_RiffChunk">GSF.Media.RiffChunk</a>);
```

The ListInfoChunk type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_ListInfoChunk__ctor">ListInfoChunk</a></td><td>
Reads a new WAVE list info section from the specified stream.</td></tr></table>&nbsp;
<a href="#listinfochunk-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_RiffChunk_BinaryLength">BinaryLength</a></td><td>
Gets the length of a <a href="T_GSF_Media_RiffChunk">RiffChunk</a> consisting of type ID and chunk size (i.e., 8 bytes).
 (Inherited from <a href="T_GSF_Media_RiffChunk">RiffChunk</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_RiffChunk_ChunkSize">ChunkSize</a></td><td>
Size of <a href="T_GSF_Media_RiffChunk">RiffChunk</a>.
 (Inherited from <a href="T_GSF_Media_RiffChunk">RiffChunk</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_ListInfoChunk_InfoStrings">InfoStrings</a></td><td>
Gets list of info strings from list info blocks of this ListInfoChunk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_RiffChunk_TypeID">TypeID</a></td><td>
Four character text identifer for RIFF chunk.
 (Inherited from <a href="T_GSF_Media_RiffChunk">RiffChunk</a>.)</td></tr></table>&nbsp;
<a href="#listinfochunk-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_RiffChunk_Clone">Clone</a></td><td>
Creates a copy of the <a href="T_GSF_Media_RiffChunk">RiffChunk</a>.
 (Inherited from <a href="T_GSF_Media_RiffChunk">RiffChunk</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_RiffChunk_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates a binary representation of this <a href="T_GSF_Media_RiffChunk">RiffChunk</a> and copies it into the given buffer.
 (Inherited from <a href="T_GSF_Media_RiffChunk">RiffChunk</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#listinfochunk-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_ListInfoChunk_RiffTypeID">RiffTypeID</a></td><td>
Type ID of a WAVE list chunk.</td></tr></table>&nbsp;
<a href="#listinfochunk-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#listinfochunk-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Media">GSF.Media Namespace</a><br />