# CachedFileStream Class
 

Represents a file stream that caches recently used blocks in memory.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.IO.CachedFileStream<br />
**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class CachedFileStream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
```

**VB**<br />
``` VB
Public Class CachedFileStream
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
```

**C++**<br />
``` C++
public ref class CachedFileStream : public <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
```

**F#**<br />
``` F#
type CachedFileStream =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.CachedFileStream = function();

Type.createClass(
	'GSF.IO.CachedFileStream',
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>);
```

The CachedFileStream type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream__ctor">CachedFileStream(String, FileMode)</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> class with the specified path, creation mode, read/write and sharing permission, the access other FileStreams can have to the same file, the buffer size, and additional file options.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream__ctor_1">CachedFileStream(String, FileMode, FileAccess)</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> class with the specified path, creation mode, read/write and sharing permission, the access other FileStreams can have to the same file, the buffer size, and additional file options.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream__ctor_2">CachedFileStream(String, FileMode, FileAccess, FileShare)</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> class with the specified path, creation mode, read/write and sharing permission, the access other FileStreams can have to the same file, the buffer size, and additional file options.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream__ctor_3">CachedFileStream(String, FileMode, FileAccess, FileShare, Int32)</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> class with the specified path, creation mode, read/write and sharing permission, the access other FileStreams can have to the same file, the buffer size, and additional file options.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream__ctor_4">CachedFileStream(String, FileMode, FileAccess, FileShare, Int32, Boolean)</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> class with the specified path, creation mode, read/write and sharing permission, the access other FileStreams can have to the same file, the buffer size, and additional file options.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream__ctor_5">CachedFileStream(String, FileMode, FileAccess, FileShare, Int32, FileOptions)</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> class with the specified path, creation mode, read/write and sharing permission, the access other FileStreams can have to the same file, the buffer size, and additional file options.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream__ctor_6">CachedFileStream(String, FileMode, FileSystemRights, FileShare, Int32, FileOptions)</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> class with the specified path, creation mode, access rights and sharing permission, the buffer size, and additional file options.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream__ctor_7">CachedFileStream(String, FileMode, FileSystemRights, FileShare, Int32, FileOptions, FileSecurity)</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> class with the specified path, creation mode, access rights and sharing permission, the buffer size, additional file options, access control and audit security.</td></tr></table>&nbsp;
<a href="#cachedfilestream-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_CachedFileStream_BlockSize">BlockSize</a></td><td>
Gets the size of the cached blocks.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_CachedFileStream_CacheSize">CacheSize</a></td><td>
Gets or sets the maximum size of the cache.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_CachedFileStream_CanRead">CanRead</a></td><td>
When overridden in a derived class, gets a value indicating whether the current stream supports reading.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/0cde30tt" target="_blank">Stream.CanRead</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_CachedFileStream_CanSeek">CanSeek</a></td><td>
When overridden in a derived class, gets a value indicating whether the current stream supports seeking.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/23ke5bx8" target="_blank">Stream.CanSeek</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/e1393y88" target="_blank">CanTimeout</a></td><td>
Gets a value that determines whether the current stream can time out.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_CachedFileStream_CanWrite">CanWrite</a></td><td>
When overridden in a derived class, gets a value indicating whether the current stream supports writing.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/a83yafhb" target="_blank">Stream.CanWrite</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_CachedFileStream_Length">Length</a></td><td>
When overridden in a derived class, gets the length in bytes of the stream.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/s11f0b46" target="_blank">Stream.Length</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_CachedFileStream_Position">Position</a></td><td>
When overridden in a derived class, gets or sets the position within the current stream.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/d9936z61" target="_blank">Stream.Position</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7c9eh21k" target="_blank">ReadTimeout</a></td><td>
Gets or sets a value, in miliseconds, that determines how long the stream will attempt to read before timing out.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/47k15968" target="_blank">WriteTimeout</a></td><td>
Gets or sets a value, in miliseconds, that determines how long the stream will attempt to write before timing out.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr></table>&nbsp;
<a href="#cachedfilestream-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1atfd1k6" target="_blank">BeginRead</a></td><td>
Begins an asynchronous read operation. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh137813" target="_blank">ReadAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yhk84w80" target="_blank">BeginWrite</a></td><td>
Begins an asynchronous write operation. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh158629" target="_blank">WriteAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4sa733cf" target="_blank">Close</a></td><td>
Closes the current stream and releases any resources (such as sockets and file handles) associated with the current stream. Instead of calling this method, ensure that the stream is properly disposed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd782932" target="_blank">CopyTo(Stream)</a></td><td>
Reads the bytes from the current stream and writes them to another stream.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd783870" target="_blank">CopyTo(Stream, Int32)</a></td><td>
Reads the bytes from the current stream and writes them to another stream, using a specified buffer size.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh159084" target="_blank">CopyToAsync(Stream)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh137801" target="_blank">CopyToAsync(Stream, Int32)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream, using a specified buffer size.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh158751" target="_blank">CopyToAsync(Stream, Int32, CancellationToken)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream, using a specified buffer size and cancellation token.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sk94aky6" target="_blank">CreateWaitHandle</a></td><td> **Obsolete. **
Allocates a <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms227422" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_CachedFileStream_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> and optionally releases the managed resources.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms143450" target="_blank">Stream.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h3w78864" target="_blank">EndRead</a></td><td>
Waits for the pending asynchronous read to complete. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh137813" target="_blank">ReadAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wdw3d87b" target="_blank">EndWrite</a></td><td>
Ends an asynchronous write operation. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh158629" target="_blank">WriteAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream_Flush">Flush()</a></td><td>
Clears buffers for this stream and causes any buffered data to be written to the file.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ke2cwez4" target="_blank">Stream.Flush()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream_Flush_1">Flush(Boolean)</a></td><td>
Clears buffers for this stream and causes any buffered data to be written to the file, and also clears all intermediate file buffers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh193384" target="_blank">FlushAsync()</a></td><td>
Asynchronously clears all buffers for this stream and causes any buffered data to be written to the underlying device.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh138277" target="_blank">FlushAsync(CancellationToken)</a></td><td>
Asynchronously clears all buffers for this stream, causes any buffered data to be written to the underlying device, and monitors cancellation requests.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd383692" target="_blank">ObjectInvariant</a></td><td> **Obsolete. **
Provides support for a <a href="http://msdn2.microsoft.com/en-us/library/dd412891" target="_blank">Contract</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream_Read">Read</a></td><td>
When overridden in a derived class, reads a sequence of bytes from the current stream and advances the position within the stream by the number of bytes read.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/29tb55d8" target="_blank">Stream.Read(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh137813" target="_blank">ReadAsync(Byte[], Int32, Int32)</a></td><td>
Asynchronously reads a sequence of bytes from the current stream and advances the position within the stream by the number of bytes read.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh193669" target="_blank">ReadAsync(Byte[], Int32, Int32, CancellationToken)</a></td><td>
Asynchronously reads a sequence of bytes from the current stream, advances the position within the stream by the number of bytes read, and monitors cancellation requests.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5k3tk84z" target="_blank">ReadByte</a></td><td>
Reads a byte from the stream and advances the position within the stream by one byte, or returns -1 if at the end of the stream.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream_Seek">Seek</a></td><td>
When overridden in a derived class, sets the position within the current stream.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/x3d54zs7" target="_blank">Stream.Seek(Int64, SeekOrigin)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream_SetLength">SetLength</a></td><td>
When overridden in a derived class, sets the length of the current stream.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7c2w1ac6" target="_blank">Stream.SetLength(Int64)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_CachedFileStream_Write">Write</a></td><td>
When overridden in a derived class, writes a sequence of bytes to the current stream and advances the current position within this stream by the number of bytes written.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/xsfehx6h" target="_blank">Stream.Write(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh158629" target="_blank">WriteAsync(Byte[], Int32, Int32)</a></td><td>
Asynchronously writes a sequence of bytes to the current stream and advances the current position within this stream by the number of bytes written.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh137799" target="_blank">WriteAsync(Byte[], Int32, Int32, CancellationToken)</a></td><td>
Asynchronously writes a sequence of bytes to the current stream, advances the current position within this stream by the number of bytes written, and monitors cancellation requests.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/015bdtez" target="_blank">WriteByte</a></td><td>
Writes a byte to the current position in the stream and advances the position within the stream by one byte.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr></table>&nbsp;
<a href="#cachedfilestream-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_CachedFileStream_DefaultBlockSize">DefaultBlockSize</a></td><td>
Default value for the <a href="P_GSF_IO_CachedFileStream_BlockSize">BlockSize</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_CachedFileStream_DefaultCacheSize">DefaultCacheSize</a></td><td>
Default value for the <a href="P_GSF_IO_CachedFileStream_CacheSize">CacheSize</a> property.</td></tr></table>&nbsp;
<a href="#cachedfilestream-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Compress_3">Compress(CompressionStrength)</a></td><td>Overloaded.  
Compress a stream using specified compression strength.
 (Defined by <a href="T_GSF_IO_Compression_CompressionExtensions">CompressionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Compress_4">Compress(Stream, CompressionStrength, Action(ProcessProgress(Int64)))</a></td><td>Overloaded.  
Compress a stream onto given output stream using specified compression strength.
 (Defined by <a href="T_GSF_IO_Compression_CompressionExtensions">CompressionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_CopyStream">CopyStream</a></td><td>
Copies input <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> onto output <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_CopyTo">CopyTo</a></td><td>
Writes the contents of a stream to the provided stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Decompress_2">Decompress()</a></td><td>Overloaded.  
Decompress a stream.
 (Defined by <a href="T_GSF_IO_Compression_CompressionExtensions">CompressionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Decompress_3">Decompress(Stream, Action(ProcessProgress(Int64)))</a></td><td>Overloaded.  
Decompress a stream onto given output stream.
 (Defined by <a href="T_GSF_IO_Compression_CompressionExtensions">CompressionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Decrypt_4">Decrypt(Byte[], Byte[], CipherStrength)</a></td><td>Overloaded.  
Returns a stream of decrypted data for the given parameters.
 (Defined by <a href="T_GSF_Security_Cryptography_Cipher">Cipher</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Decrypt_5">Decrypt(Stream, Byte[], Byte[], CipherStrength, Action(ProcessProgress(Int64)))</a></td><td>Overloaded.  
Decrypts input stream onto output stream for the given parameters.
 (Defined by <a href="T_GSF_Security_Cryptography_Cipher">Cipher</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Data_DataSetExtensions_DeserializeToDataSet">DeserializeToDataSet</a></td><td>
Deserializes a <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Data_DataSetExtensions">DataSetExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Encrypt_4">Encrypt(Byte[], Byte[], CipherStrength)</a></td><td>Overloaded.  
Returns a stream of encrypted data for the given parameters.
 (Defined by <a href="T_GSF_Security_Cryptography_Cipher">Cipher</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Encrypt_5">Encrypt(Stream, Byte[], Byte[], CipherStrength, Action(ProcessProgress(Int64)))</a></td><td>Overloaded.  
Encrypts input stream onto output stream for the given parameters.
 (Defined by <a href="T_GSF_Security_Cryptography_Cipher">Cipher</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Read7BitUInt32">Read7BitUInt32</a></td><td>
Reads the 7-bit encoded value from the stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadAll">ReadAll</a></td><td>
Reads all of the provided bytes. Will not return prematurely, but continue to execute a <a href="http://msdn2.microsoft.com/en-us/library/29tb55d8" target="_blank">Read(Byte[], Int32, Int32)</a> command until the entire *length* has been read.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadBoolean">ReadBoolean</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadBytes">ReadBytes()</a></td><td>Overloaded.  
Reads a byte array from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>. The number of bytes should be prefixed in the stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadBytes_1">ReadBytes(Int32)</a></td><td>Overloaded.  
Reads a byte array from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>. The number of bytes should be prefixed in the stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadChar">ReadChar</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadDateTime">ReadDateTime</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadDecimal">ReadDecimal</a></td><td>
Reads a decimal from the stream in Little Endian bytes.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadDouble">ReadDouble</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadGuid">ReadGuid</a></td><td>
Reads a Guid from the stream in Little Endian bytes.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt16">ReadInt16</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt32">ReadInt32</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt32Collection">ReadInt32Collection</a></td><td>
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt64">ReadInt64</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadNextByte">ReadNextByte</a></td><td>
Read a byte from the stream. Will throw an exception if the end of the stream has been reached.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadNullableString">ReadNullableString</a></td><td>
Reads a string from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> that was encoded in UTF8. Value can be null and is prefixed with a boolean.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadObject">ReadObject</a></td><td>
Reads an object from a stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadSByte">ReadSByte</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadSingle">ReadSingle</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadStream">ReadStream</a></td><td>
Reads entire <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> contents, and returns <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> array of data.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadString">ReadString</a></td><td>
Reads a string from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> that was encoded in UTF8.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadStringCollection">ReadStringCollection</a></td><td>
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadUInt16">ReadUInt16</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadUInt32">ReadUInt32</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadUInt64">ReadUInt64</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_1">Write(Byte)</a></td><td>Overloaded.  
Writes the supplied *value* to  in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write">Write(Boolean)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_11">Write(SByte)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_8">Write(Int16)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_14">Write(UInt16)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_3">Write(Char)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_9">Write(Int32)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_15">Write(UInt32)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_12">Write(Single)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_10">Write(Int64)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_16">Write(UInt64)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_6">Write(Double)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_4">Write(DateTime)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_5">Write(Decimal)</a></td><td>Overloaded.  
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_7">Write(Guid)</a></td><td>Overloaded.  
Writes a guid in little endian bytes to the stream
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_2">Write(Byte[])</a></td><td>Overloaded.  
Writes the entire buffer to the *stream*
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_13">Write(String)</a></td><td>Overloaded.  
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_WriteCollection_1">WriteCollection(ICollection(String))</a></td><td>Overloaded.  
Writes the supplied Collection to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_WriteCollection">WriteCollection(ICollection(Int32))</a></td><td>Overloaded.  
Writes the supplied Collection to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_WriteNullable">WriteNullable</a></td><td>
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding with a prefix if the value is null
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_WriteObject">WriteObject</a></td><td>
Encodes an object on a stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_WriteWithLength">WriteWithLength</a></td><td>
Writes the supplied *value* to *stream* along with prefixing the length so it can be properly read as a unit.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr></table>&nbsp;
<a href="#cachedfilestream-class">Back to Top</a>

## Remarks

This class was developed as a wrapper around <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> with the same basic functionality. This stream treats the file as a collection of contiguous blocks which can be loaded into an in-memory lookup table to greatly improve seek times. This class generally performs significantly better than the standard FileStream class when maintaining multiple file pointers and frequently seeking back and forth between them. For an example of a good use-case, consider copying a list of serialized objects from one location in the file to another without loading the whole list into memory.

This class likely will not perform significantly better or worse than the standard FileStream when performing strictly sequential reads or writes. For an example of a bad use-case, consider reading a list of objects into memory or simply appending new data to the end of the file. In both of these cases, it may be better to use the standard FileStream for less memory overhead and more predictable flush behavior.

Blocks are loaded into memory as they are used (for read/write operations) and will be kept in memory for as long as possible. Blocks can only be flushed from the cache by decreasing the cache size or by accessing a non-cached block when the cache is already full. In these cases, a least recently used algorithm is executed to determine which blocks should be removed from the cache either to decrease the size of the cache or to make room for a new block.

Write operations are also cached such that they will not be committed to the file until the block is removed from the cache or a call to <a href="M_GSF_IO_CachedFileStream_Flush">Flush()</a> has been made. This can have some additional implications as compared to the standard FileStream. For instance, write operations may not be committed to the file in the order in which they were executed. Users of this class will need to be judicious about when and how often they call Flush.


## See Also


#### Reference
<a href="N_GSF_IO">GSF.IO Namespace</a><br />