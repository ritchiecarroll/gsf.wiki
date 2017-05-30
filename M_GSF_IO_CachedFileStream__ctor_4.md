# CachedFileStream Constructor (String, FileMode, FileAccess, FileShare, Int32, Boolean)
 

Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> class with the specified path, creation mode, read/write and sharing permission, the access other FileStreams can have to the same file, the buffer size, and additional file options.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CachedFileStream(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> path,
	<a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> mode,
	<a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> access,
	<a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a> share,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> blockSize,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useAsync
)
```

**VB**<br />
``` VB
Public Sub New ( 
	path As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	mode As <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a>,
	access As <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a>,
	share As <a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a>,
	blockSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	useAsync As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
CachedFileStream(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ path, 
	<a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> mode, 
	<a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> access, 
	<a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a> share, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> blockSize, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useAsync
)
```

**F#**<br />
``` F#
new : 
        path : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        mode : <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> * 
        access : <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> * 
        share : <a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a> * 
        blockSize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        useAsync : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> CachedFileStream
```

**JavaScript**<br />
``` JavaScript
GSF.IO.CachedFileStream = function(path, mode, access, share, blockSize, useAsync);
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A relative or absolute path for the file that the current FileStream object will encapsulate.</dd><dt>mode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">System.IO.FileMode</a><br />A constant that determines how to open or create the file.</dd><dt>access</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">System.IO.FileAccess</a><br />A constant that determines how the file can be accessed by the FileStream object. This gets the <a href="http://msdn2.microsoft.com/en-us/library/bbye27h7" target="_blank">CanRead</a> and <a href="http://msdn2.microsoft.com/en-us/library/c576dk58" target="_blank">CanWrite</a> properties of the FileStream object. <a href="http://msdn2.microsoft.com/en-us/library/197fa73c" target="_blank">CanSeek</a> is true if *path* specifies a disk file.</dd><dt>share</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">System.IO.FileShare</a><br />A constant that determines how the file will be shared by processes.</dd><dt>blockSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A positive <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> value greater than 0 indicating the block size. For *blockSize* values between one and eight, the actual block size is set to eight bytes.</dd><dt>useAsync</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Specifies whether to use asynchronous I/O or synchronous I/O. However, note that the underlying operating system might not support asynchronous I/O, so when specifying true, the handle might be opened synchronously depending on the platform. When opened asynchronously, the <a href="http://msdn2.microsoft.com/en-us/library/zxt5ahzw" target="_blank">BeginRead(Byte[], Int32, Int32, AsyncCallback, Object)</a> and <a href="http://msdn2.microsoft.com/en-us/library/t7e3td2c" target="_blank">BeginWrite(Byte[], Int32, Int32, AsyncCallback, Object)</a> methods perform better on large reads or writes, but they might be much slower for small reads or writes. If the application is designed to take advantage of asynchronous I/O, set the *useAsync* parameter to true. Using asynchronous I/O correctly can speed up applications by as much as a factor of 10, but using it without redesigning the application for asynchronous I/O can decrease performance by as much as a factor of 10.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*path* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*path* is an empty string (""), contains only white space, or contains one or more invalid characters. -or-*path* refers to a non-file device, such as "con:", "com1:", "lpt1:", etc. in an NTFS environment.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>*path* refers to a non-file device, such as "con:", "com1:", "lpt1:", etc. in a non-NTFS environment.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*blockSize* is negative or zero.-or- *mode*, *access*, or *share* contain an invalid value.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a></td><td>The file cannot be found, such as when *mode* is FileMode.Truncate or FileMode.Open, and the file specified by *path* does not exist. The file must already exist in these modes.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error, such as specifying FileMode.CreateNew when the file specified by *path* already exists, occurred.-or-The stream has been closed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/yx0zh807" target="_blank">SecurityException</a></td><td>The caller does not have the required permission.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/df5tffh6" target="_blank">DirectoryNotFoundException</a></td><td>The specified path is invalid, such as being on an unmapped drive.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>The *access* requested is not permitted by the operating system for the specified *path*, such as when *access* is Write or ReadWrite and the file or directory is set for read-only access.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/0za1eh22" target="_blank">PathTooLongException</a></td><td>The specified path, file name, or both exceed the system-defined maximum length. For example, on Windows-based platforms, paths must be less than 248 characters, and file names must be less than 260 characters.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_CachedFileStream">CachedFileStream Class</a><br /><a href="Overload_GSF_IO_CachedFileStream__ctor">CachedFileStream Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />