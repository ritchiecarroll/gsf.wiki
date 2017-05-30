# RiffChunk Class
 

Represents the type ID and size for a "chunk" in a RIFF media format file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Media.RiffChunk<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Media_ListInfoChunk">GSF.Media.ListInfoChunk</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Media_RiffHeaderChunk">GSF.Media.RiffHeaderChunk</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Media_WaveDataChunk">GSF.Media.WaveDataChunk</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Media_WaveFormatChunk">GSF.Media.WaveFormatChunk</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class RiffChunk : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**VB**<br />
``` VB
Public Class RiffChunk
	Implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**C++**<br />
``` C++
public ref class RiffChunk : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**F#**<br />
``` F#
type RiffChunk =  
    class
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Media.RiffChunk = function();

Type.createClass(
	'GSF.Media.RiffChunk',
	null,
	<a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a>);
```

The RiffChunk type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_RiffChunk__ctor_1">RiffChunk(String)</a></td><td>
Constructs a new RiffChunk for the given *typeID*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Media_RiffChunk__ctor">RiffChunk(RiffChunk, String)</a></td><td>
Constructor for derived classes used to initialize and validate RiffChunk properties.</td></tr></table>&nbsp;
<a href="#riffchunk-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_RiffChunk_BinaryLength">BinaryLength</a></td><td>
Gets the length of a RiffChunk consisting of type ID and chunk size (i.e., 8 bytes).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_RiffChunk_ChunkSize">ChunkSize</a></td><td>
Size of RiffChunk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_RiffChunk_TypeID">TypeID</a></td><td>
Four character text identifer for RIFF chunk.</td></tr></table>&nbsp;
<a href="#riffchunk-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_RiffChunk_Clone">Clone</a></td><td>
Creates a copy of the RiffChunk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_RiffChunk_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates a binary representation of this RiffChunk and copies it into the given buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_RiffChunk_ReadNext">ReadNext</a></td><td>
Attempts to read the next RIFF chunk from the *source* stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#riffchunk-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_RiffChunk_FixedLength">FixedLength</a></td><td>
The fixed byte length of a RiffChunk instance.</td></tr></table>&nbsp;
<a href="#riffchunk-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_BinaryImage">BinaryImage</a></td><td>
Returns a binary image of an object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_CopyBinaryImageToStream">CopyBinaryImageToStream</a></td><td>
Copies binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_PhasorProtocols_Common_CopyImage">CopyImage</a></td><td>
This is a common optimized block copy function for any kind of data.
 (Defined by <a href="T_GSF_PhasorProtocols_Common">Common</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_ParseBinaryImageFromStream">ParseBinaryImageFromStream</a></td><td>
Parses binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr></table>&nbsp;
<a href="#riffchunk-class">Back to Top</a>

## Remarks

The Resource Interchange File Format (RIFF) is a generic meta-format for storing data in tagged chunks. It was introduced in 1991 by Microsoft and IBM, and was presented by Microsoft as the default format for Windows 3.1 multimedia files. It is based on Electronic Arts's Interchange File Format, introduced in 1985, the only difference being that multi-byte integers are in little-endian format, native to the 80x86 processor series used in IBM PCs, rather than the big-endian format native to the 68k processor series used in Amiga and Apple Macintosh computers, where IFF files were heavily used. (The specification for AIFF, the big-endian analogue of RIFF, was published by Apple Computer in 1988.) The Microsoft implementation is mostly known through file formats like AVI, ANI and WAV, which use the RIFF meta-format as their basis.

Some common RIFF file types:
&nbsp;<table><tr><th>File extension</th><th>Description</th></tr><tr><td>WAV</td><td>Windows audio file</td></tr><tr><td>AVI</td><td>Windows audio/video file</td></tr><tr><td>ANI</td><td>Animated Windows cursors</td></tr><tr><td>RMI</td><td>Windows RIFF MIDI file</td></tr><tr><td>CDR</td><td>CorelDRAW vector graphics file</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Media">GSF.Media Namespace</a><br />