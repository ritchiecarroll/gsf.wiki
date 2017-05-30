# WaveFile Class
 

Represents a waveform audio format file (WAV).


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Media.WaveFile<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Media_Music_Song">GSF.Media.Music.Song</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class WaveFile
```

**VB**<br />
``` VB
Public Class WaveFile
```

**C++**<br />
``` C++
public ref class WaveFile
```

**F#**<br />
``` F#
type WaveFile =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFile = function();

Type.createClass(
	'GSF.Media.WaveFile');
```

The WaveFile type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile__ctor">WaveFile()</a></td><td>
Creates a new empty in-memory wave file using standard CD quality settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile__ctor_4">WaveFile(Int32, Int16, Int16)</a></td><td>
Creates a new empty in-memory wave file in Pulse Code Modulation (PCM) audio format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile__ctor_2">WaveFile(SampleRate, BitsPerSample, DataChannels)</a></td><td>
Creates a new empty in-memory wave file in Pulse Code Modulation (PCM) audio format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile__ctor_5">WaveFile(Int32, Int16, Int16, UInt16)</a></td><td>
Creates a new empty in-memory wave file in specified audio format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile__ctor_1">WaveFile(RiffHeaderChunk, WaveFormatChunk, WaveDataChunk, ListInfoChunk)</a></td><td>
Creates a new empty in-memory wave file using existing constituent chunks.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile__ctor_3">WaveFile(SampleRate, BitsPerSample, DataChannels, WaveFormat)</a></td><td>
Creates a new empty in-memory wave file in specified audio format.</td></tr></table>&nbsp;
<a href="#wavefile-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_AmplitudeScalar">AmplitudeScalar</a></td><td>
Returns the amplitude scalar for the given bits per sample of the WaveFile (i.e., maximum value for given <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a>).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_AudioFormat">AudioFormat</a></td><td>
Gets or sets audio format used by the WaveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_AudioLength">AudioLength</a></td><td>
Gets calculated audio length.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a></td><td>
Gets or sets number of bits-per-sample in the WaveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_BlockAlignment">BlockAlignment</a></td><td>
Gets or sets the block size of a complete sample of data (i.e., samples for all channels of data at one instant in time).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_ByteRate">ByteRate</a></td><td>
Gets or sets the byte rate used for buffer estimation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_Channels">Channels</a></td><td>
Gets or sets number of audio channels in the WaveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_DataChunk">DataChunk</a></td><td>
Gets or sets the <a href="T_GSF_Media_WaveDataChunk">WaveDataChunk</a> of this WaveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_ExtraParameters">ExtraParameters</a></td><td>
Gets or sets any extra parameters defined in the format header of the WaveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_ExtraParametersSize">ExtraParametersSize</a></td><td>
Gets the size of the <a href="P_GSF_Media_WaveFile_ExtraParameters">ExtraParameters</a> buffer, if defined.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_FormatChunk">FormatChunk</a></td><td>
Gets or sets the <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a> of this WaveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_HeaderChunk">HeaderChunk</a></td><td>
Gets or sets the <a href="T_GSF_Media_RiffHeaderChunk">RiffHeaderChunk</a> of this WaveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_InfoChunk">InfoChunk</a></td><td>
Gets the <a href="T_GSF_Media_ListInfoChunk">ListInfoChunk</a> of this WaveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_InfoStrings">InfoStrings</a></td><td>
Gets list of info strings available in this WaveFile if any were available during load; otherwise an empty dictionary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_SampleBlocks">SampleBlocks</a></td><td>
Accesses each individual block of sample data indexed by time.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_SampleRate">SampleRate</a></td><td>
Gets or sets the sample rate (i.e., the number of samples per second) defined in the WaveFile.</td></tr></table>&nbsp;
<a href="#wavefile-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_AddSample">AddSample</a></td><td>
Add the sample to the wave file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_AddSampleBlock">AddSampleBlock</a></td><td>
Adds a block of samples in native format to the wave file (e.g., if <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> = 16, parameters need to be Int16 values). Note that <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a> parameter type is implicitly castable to common native types, including floating points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_AddSamples">AddSamples</a></td><td>
Adds a series of samples, one per channel, to the wave file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_WaveFile_Append">Append</a></td><td>
Appends wave files together, one after another, into a single file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_CastSample">CastSample</a></td><td>
Casts sample value to its equivalent native type based on defined <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> and <a href="P_GSF_Media_WaveFile_AudioFormat">AudioFormat</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_Clone">Clone</a></td><td>
Creates a deeply cloned copy of the WaveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_WaveFile_CloneSampleBlock">CloneSampleBlock</a></td><td>
Performs a deep clone of all the channel samples in a sample block.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_WaveFile_Combine">Combine(WaveFile[])</a></td><td>
Combines wave files together, all starting at the same time, into a single file. This has the effect of playing two sound tracks simultaneously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_WaveFile_Combine_1">Combine(WaveFile[], Double[])</a></td><td>
Combines wave files together, all starting at the same time, into a single file. This has the effect of playing two sound tracks simultaneously.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_GetSampleTypeCode">GetSampleTypeCode</a></td><td>
Determines sample data type code based on defined <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> and <a href="P_GSF_Media_WaveFile_AudioFormat">AudioFormat</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_WaveFile_Load">Load(Stream, Boolean)</a></td><td>
Creates a new in-memory wave loaded from an existing wave audio stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_WaveFile_Load_1">Load(String, Boolean)</a></td><td>
Creates a new in-memory wave loaded from an existing wave file.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_Play">Play</a></td><td>
Plays the wave file using <a href="http://msdn2.microsoft.com/en-us/library/ms143766" target="_blank">SoundPlayer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_Reverse">Reverse</a></td><td>
Reverses the data samples in the wave file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_Save">Save(Stream)</a></td><td>
Saves wave file to the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_Save_1">Save(String)</a></td><td>
Saves wave file to the specified file name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#wavefile-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#wavefile-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Media">GSF.Media Namespace</a><br />