# PatternDecompressor Methods
 

The <a href="T_GSF_IO_Compression_PatternDecompressor">PatternDecompressor</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_AugmentBuffer">AugmentBuffer(Byte[])</a></td><td>
Inserts the given data into the data buffer for decompression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_AugmentBuffer_1">AugmentBuffer(Byte[], Int32)</a></td><td>
Inserts the given data into the data buffer for decompression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_AugmentBuffer_2">AugmentBuffer(Byte[], Int32, Int32)</a></td><td>
Inserts the given data into the data buffer for decompression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress">Decompress(Byte)</a></td><td>
Decompresses four bytes of data and writes the data into an 8-bit integer. The high-order bytes are discarded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress_1">Decompress(Byte[])</a></td><td>
Decompresses enough bytes of data to fill up the *buffer*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress_4">Decompress(Double)</a></td><td>
Decompresses eight bytes of data and writes the data into a 64-bit floating point number.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress_5">Decompress(Int16)</a></td><td>
Decompresses four bytes of data and writes the data into a 16-bit signed integer. The high-order bytes are discarded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress_6">Decompress(Int32)</a></td><td>
Decompresses four bytes of data and writes the data into a 32-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress_7">Decompress(Int64)</a></td><td>
Decompresses eight bytes of data and writes the data into a 64-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress_8">Decompress(Single)</a></td><td>
Decompresses four bytes of data and writes the data into a 32-bit floating point number.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress_9">Decompress(UInt16)</a></td><td>
Decompresses four bytes of data and writes the data into a 16-bit unsigned integer. The high-order bytes are discarded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress_10">Decompress(UInt32)</a></td><td>
Decompresses four bytes of data and writes the data into a 32-bit unsigned integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress_11">Decompress(UInt64)</a></td><td>
Decompresses eight bytes of data and writes the data into a 64-bit unsigned integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress_2">Decompress(Byte[], Int32)</a></td><td>
Decompresses *length* bytes of data and places it in the *buffer*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Decompress_3">Decompress(Byte[], Int32, Int32)</a></td><td>
Decompresses *length* bytes of data and places it in the *buffer* starting at *offset*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_DecompressBuffer">DecompressBuffer</a></td><td>
Decompress a byte array containing a sequential list of compressed 32-bit structures (e.g., floating point numbers, integers or unsigned integers) using a patterned compression method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_EmptyBuffer">EmptyBuffer</a></td><td>
Clears out the data buffer so that subsequent calls to the Decompress methods do not use the data that was previously in the data buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_MaximumSizeDecompressed">MaximumSizeDecompressed</a></td><td>
Given the size of a compressed buffer, provides the maximum possible size of the decompressed data.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternDecompressor_Reset">Reset</a></td><td>
Resets the decompressor by flushing the back buffer. Subsequent calls to the Decompress methods will not be decompressed using previously decompressed values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#patterndecompressor-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#patterndecompressor-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_IO_Compression_PatternDecompressor">PatternDecompressor Class</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />