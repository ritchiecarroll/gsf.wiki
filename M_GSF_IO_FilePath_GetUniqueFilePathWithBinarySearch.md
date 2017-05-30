# FilePath.GetUniqueFilePathWithBinarySearch Method 
 

Gets a unique file path for the given file by checking for name collisions and adding a sequence number to the end of the file name if there is a collision.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetUniqueFilePathWithBinarySearch(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> originalFilePath
)
```

**VB**<br />
``` VB
Public Shared Function GetUniqueFilePathWithBinarySearch ( 
	originalFilePath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetUniqueFilePathWithBinarySearch(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ originalFilePath
)
```

**F#**<br />
``` F#
static member GetUniqueFilePathWithBinarySearch : 
        originalFilePath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.FilePath.GetUniqueFilePathWithBinarySearch = function(originalFilePath);
```


#### Parameters
&nbsp;<dl><dt>originalFilePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the original file before adding the sequence number.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The unique path to the file.

## Remarks
This method is designed to handle the case where the user wishes to create a file in a folder with a given name when there is a possibility that the name is already taken. Using this method, it is possible to create files with names in the following format: <ul><li>File.ext</li><li>File (1).ext</li><li>File (2).ext</li><li>...</li></ul> This method uses a binary search to find a unique file name, so it is suitable for situations where a large number of files will be created with the same file name, and the next unique file name needs to be found relatively quickly. It will not always detect gaps in the sequence numbers that can occur when files are deleted (for instance, if "File (1).ext" were deleted from the list above).

## See Also


#### Reference
<a href="T_GSF_IO_FilePath">FilePath Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />