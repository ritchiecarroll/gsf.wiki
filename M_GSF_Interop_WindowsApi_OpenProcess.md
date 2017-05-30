# WindowsApi.OpenProcess Method 
 

Win32 OpenProcess function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("kernel32.dll", SetLastError = true)]
public static <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> OpenProcess(
	<a href="T_GSF_Interop_WindowsApi_ProcessAccessTypes">WindowsApi.ProcessAccessTypes</a> dwDesiredAccess,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> bInheritHandle,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> dwProcessId
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("kernel32.dll", SetLastError := true>]
Public Shared Function OpenProcess ( 
	dwDesiredAccess As <a href="T_GSF_Interop_WindowsApi_ProcessAccessTypes">WindowsApi.ProcessAccessTypes</a>,
	bInheritHandle As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	dwProcessId As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"kernel32.dll", SetLastError = true)]
static <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> OpenProcess(
	<a href="T_GSF_Interop_WindowsApi_ProcessAccessTypes">WindowsApi.ProcessAccessTypes</a> dwDesiredAccess, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> bInheritHandle, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> dwProcessId
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("kernel32.dll", SetLastError = true)>]
static member OpenProcess : 
        dwDesiredAccess : <a href="T_GSF_Interop_WindowsApi_ProcessAccessTypes">WindowsApi.ProcessAccessTypes</a> * 
        bInheritHandle : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        dwProcessId : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.OpenProcess = function(dwDesiredAccess, bInheritHandle, dwProcessId);
```


#### Parameters
&nbsp;<dl><dt>dwDesiredAccess</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_ProcessAccessTypes">GSF.Interop.WindowsApi.ProcessAccessTypes</a><br />\[Missing <param name="dwDesiredAccess"/> documentation for "M:GSF.Interop.WindowsApi.OpenProcess(GSF.Interop.WindowsApi.ProcessAccessTypes,System.Boolean,System.UInt32)"\]</dd><dt>bInheritHandle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="bInheritHandle"/> documentation for "M:GSF.Interop.WindowsApi.OpenProcess(GSF.Interop.WindowsApi.ProcessAccessTypes,System.Boolean,System.UInt32)"\]</dd><dt>dwProcessId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="dwProcessId"/> documentation for "M:GSF.Interop.WindowsApi.OpenProcess(GSF.Interop.WindowsApi.ProcessAccessTypes,System.Boolean,System.UInt32)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.OpenProcess(GSF.Interop.WindowsApi.ProcessAccessTypes,System.Boolean,System.UInt32)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />