# CachedFileStream Constructor (String, FileMode)
 

Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> class with the specified path, creation mode, read/write and sharing permission, the access other FileStreams can have to the same file, the buffer size, and additional file options.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CachedFileStream(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> path,
	<a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> mode
)
```

**VB**<br />
``` VB
Public Sub New ( 
	path As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	mode As <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a>
)
```

**C++**<br />
``` C++
public:
CachedFileStream(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ path, 
	<a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> mode
)
```

**F#**<br />
``` F#
new : 
        path : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        mode : <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> -> CachedFileStream
```

**JavaScript**<br />
``` JavaScript
GSF.IO.CachedFileStream = function(path, mode);
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A relative or absolute path for the file that the current FileStream object will encapsulate.</dd><dt>mode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">System.IO.FileMode</a><br />A constant that determines how to open or create the file.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*path* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*path* is an empty string (""), contains only white space, or contains one or more invalid characters. -or-*path* refers to a non-file device, such as "con:", "com1:", "lpt1:", etc. in an NTFS environment.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>*path* refers to a non-file device, such as "con:", "com1:", "lpt1:", etc. in a non-NTFS environment.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*mode* contains an invalid value.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a></td><td>The file cannot be found, such as when *mode* is FileMode.Truncate or FileMode.Open, and the file specified by *path* does not exist. The file must already exist in these modes.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error, such as specifying FileMode.CreateNew when the file specified by *path* already exists, occurred.-or-The stream has been closed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/yx0zh807" target="_blank">SecurityException</a></td><td>The caller does not have the required permission.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/df5tffh6" target="_blank">DirectoryNotFoundException</a></td><td>The specified path is invalid, such as being on an unmapped drive.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/0za1eh22" target="_blank">PathTooLongException</a></td><td>The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_CachedFileStream">CachedFileStream Class</a><br /><a href="Overload_GSF_IO_CachedFileStream__ctor">CachedFileStream Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />