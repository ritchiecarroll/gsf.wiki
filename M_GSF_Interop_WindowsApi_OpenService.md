# WindowsApi.OpenService Method 
 

Win32 OpenService function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError = true)]
public static <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> OpenService(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> hSCManager,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> lpServiceName,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwDesiredAccess
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError := true>]
Public Shared Function OpenService ( 
	hSCManager As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	lpServiceName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	dwDesiredAccess As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"advapi32.dll", SetLastError = true)]
static <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> OpenService(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> hSCManager, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ lpServiceName, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwDesiredAccess
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError = true)>]
static member OpenService : 
        hSCManager : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> * 
        lpServiceName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        dwDesiredAccess : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.OpenService = function(hSCManager, lpServiceName, dwDesiredAccess);
```


#### Parameters
&nbsp;<dl><dt>hSCManager</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="hSCManager"/> documentation for "M:GSF.Interop.WindowsApi.OpenService(System.IntPtr,System.String,System.Int32)"\]</dd><dt>lpServiceName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="lpServiceName"/> documentation for "M:GSF.Interop.WindowsApi.OpenService(System.IntPtr,System.String,System.Int32)"\]</dd><dt>dwDesiredAccess</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="dwDesiredAccess"/> documentation for "M:GSF.Interop.WindowsApi.OpenService(System.IntPtr,System.String,System.Int32)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.OpenService(System.IntPtr,System.String,System.Int32)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />