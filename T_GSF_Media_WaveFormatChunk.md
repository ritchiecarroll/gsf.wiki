# WaveFormatChunk Class
 

Represents the format chunk in a WAVE media format file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Media_RiffChunk">GSF.Media.RiffChunk</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Media.WaveFormatChunk<br />
**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class WaveFormatChunk : <a href="T_GSF_Media_RiffChunk">RiffChunk</a>, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**VB**<br />
``` VB
Public Class WaveFormatChunk
	Inherits <a href="T_GSF_Media_RiffChunk">RiffChunk</a>
	Implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**C++**<br />
``` C++
public ref class WaveFormatChunk : public <a href="T_GSF_Media_RiffChunk">RiffChunk</a>, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**F#**<br />
``` F#
type WaveFormatChunk =  
    class
        inherit <a href="T_GSF_Media_RiffChunk">RiffChunk</a>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFormatChunk = function();

Type.createClass(
	'GSF.Media.WaveFormatChunk',
	<a href="T_GSF_Media_RiffChunk">GSF.Media.RiffChunk</a>,
	<a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a>);
```

The WaveFormatChunk type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFormatChunk__ctor">WaveFormatChunk(RiffChunk, Stream)</a></td><td>
Reads a new WaveFormatChunk from the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFormatChunk__ctor_1">WaveFormatChunk(Int32, Int16, Int16, UInt16)</a></td><td>
Constructs a new WaveFormatChunk using the specified audio parameters.</td></tr></table>&nbsp;
<a href="#waveformatchunk-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFormatChunk_AudioFormat">AudioFormat</a></td><td>
Gets or sets audio format used by the <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFormatChunk_BinaryLength">BinaryLength</a></td><td>
Gets the length of WaveFormatChunk.
 (Overrides <a href="P_GSF_Media_RiffChunk_BinaryLength">RiffChunk.BinaryLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFormatChunk_BitsPerSample">BitsPerSample</a></td><td>
Gets or sets number of bits-per-sample in the <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFormatChunk_BlockAlignment">BlockAlignment</a></td><td>
Gets or sets the block size of a complete sample of data (i.e., samples for all channels of data at one instant in time).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFormatChunk_ByteRate">ByteRate</a></td><td>
Gets or sets the byte rate used for buffer estimation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFormatChunk_Channels">Channels</a></td><td>
Gets or sets number of audio channels in the <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFormatChunk_ChunkSize">ChunkSize</a></td><td>
Size of WaveFormatChunk.
 (Overrides <a href="P_GSF_Media_RiffChunk_ChunkSize">RiffChunk.ChunkSize</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFormatChunk_ExtraParameters">ExtraParameters</a></td><td>
Gets or sets any extra parameters defined in the format header of the <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFormatChunk_ExtraParametersSize">ExtraParametersSize</a></td><td>
Gets the size of the <a href="P_GSF_Media_WaveFormatChunk_ExtraParameters">ExtraParameters</a> buffer, if defined.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFormatChunk_SampleRate">SampleRate</a></td><td>
Gets or sets the sample rate (i.e., the number of samples per second) defined in the <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_RiffChunk_TypeID">TypeID</a></td><td>
Four character text identifer for RIFF chunk.
 (Inherited from <a href="T_GSF_Media_RiffChunk">RiffChunk</a>.)</td></tr></table>&nbsp;
<a href="#waveformatchunk-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFormatChunk_CastSample">CastSample</a></td><td>
Casts sample value to its equivalent native type based on defined <a href="P_GSF_Media_WaveFormatChunk_BitsPerSample">BitsPerSample</a> and <a href="P_GSF_Media_WaveFormatChunk_AudioFormat">AudioFormat</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFormatChunk_Clone">Clone</a></td><td>
Creates a copy of the WaveFormatChunk.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFormatChunk_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates a binary representation of this WaveFormatChunk and copies it into the given buffer.
 (Overrides <a href="M_GSF_Media_RiffChunk_GenerateBinaryImage">RiffChunk.GenerateBinaryImage(Byte[], Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFormatChunk_GetSampleTypeCode">GetSampleTypeCode</a></td><td>
Determines sample data type code based on defined <a href="P_GSF_Media_WaveFormatChunk_BitsPerSample">BitsPerSample</a> and <a href="P_GSF_Media_WaveFormatChunk_AudioFormat">AudioFormat</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFormatChunk_ParseBinaryImage">ParseBinaryImage</a></td><td>
Parses WaveFormatChunk object by parsing the specified *buffer* containing a binary image.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#waveformatchunk-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_WaveFormatChunk_RiffTypeID">RiffTypeID</a></td><td>
RIFF type ID for wave format chunk (i.e., "fmt ").</td></tr></table>&nbsp;
<a href="#waveformatchunk-class">Back to Top</a>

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
<a href="#waveformatchunk-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Media">GSF.Media Namespace</a><br />