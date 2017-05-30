# WindowsApi.FlushFileBuffers Method 
 

Flushes the buffers of a specified file and causes all buffered data to be written to a file.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("KERNEL32", SetLastError = true)]
public static void FlushFileBuffers(
	<a href="http://msdn2.microsoft.com/en-us/library/3y85x3e7" target="_blank">SafeFileHandle</a> handle
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("KERNEL32", SetLastError := true>]
Public Shared Sub FlushFileBuffers ( 
	handle As <a href="http://msdn2.microsoft.com/en-us/library/3y85x3e7" target="_blank">SafeFileHandle</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"KERNEL32", SetLastError = true)]
static void FlushFileBuffers(
	<a href="http://msdn2.microsoft.com/en-us/library/3y85x3e7" target="_blank">SafeFileHandle</a>^ handle
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("KERNEL32", SetLastError = true)>]
static member FlushFileBuffers : 
        handle : <a href="http://msdn2.microsoft.com/en-us/library/3y85x3e7" target="_blank">SafeFileHandle</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.FlushFileBuffers = function(handle);
```


#### Parameters
&nbsp;<dl><dt>handle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3y85x3e7" target="_blank">Microsoft.Win32.SafeHandles.SafeFileHandle</a><br /></dd></dl>

## Remarks
Since the <a href="http://msdn2.microsoft.com/en-us/library/ee474552" target="_blank">Flush(Boolean)</a> method does not actually work, this finishes the flush to the disk file system. Which still could cache the results, but this is about the best we can do for a flush right now.

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />