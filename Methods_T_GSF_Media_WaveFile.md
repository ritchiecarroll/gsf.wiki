# WaveFile Methods
 

The <a href="T_GSF_Media_WaveFile">WaveFile</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_AddSample">AddSample</a></td><td>
Add the sample to the wave file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_AddSampleBlock">AddSampleBlock</a></td><td>
Adds a block of samples in native format to the wave file (e.g., if <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> = 16, parameters need to be Int16 values). Note that <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a> parameter type is implicitly castable to common native types, including floating points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_AddSamples">AddSamples</a></td><td>
Adds a series of samples, one per channel, to the wave file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_WaveFile_Append">Append</a></td><td>
Appends wave files together, one after another, into a single file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_CastSample">CastSample</a></td><td>
Casts sample value to its equivalent native type based on defined <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> and <a href="P_GSF_Media_WaveFile_AudioFormat">AudioFormat</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_Clone">Clone</a></td><td>
Creates a deeply cloned copy of the <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_WaveFile_CloneSampleBlock">CloneSampleBlock</a></td><td>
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
<a href="#wavefile-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#wavefile-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />