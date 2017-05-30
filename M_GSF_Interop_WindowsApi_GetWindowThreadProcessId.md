# WindowsApi.GetWindowThreadProcessId Method 
 

Win32 GetWindowThreadProcessId function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("user32.dll", SetLastError = true)]
public static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> GetWindowThreadProcessId(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> hWnd,
	out <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> lpdwProcessId
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("user32.dll", SetLastError := true>]
Public Shared Function GetWindowThreadProcessId ( 
	hWnd As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef lpdwProcessId As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"user32.dll", SetLastError = true)]
static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> GetWindowThreadProcessId(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> hWnd, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a>% lpdwProcessId
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("user32.dll", SetLastError = true)>]
static member GetWindowThreadProcessId : 
        hWnd : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> * 
        lpdwProcessId : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.GetWindowThreadProcessId = function(hWnd, lpdwProcessId);
```


#### Parameters
&nbsp;<dl><dt>hWnd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="hWnd"/> documentation for "M:GSF.Interop.WindowsApi.GetWindowThreadProcessId(System.IntPtr,System.UInt32@)"\]</dd><dt>lpdwProcessId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="lpdwProcessId"/> documentation for "M:GSF.Interop.WindowsApi.GetWindowThreadProcessId(System.IntPtr,System.UInt32@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.GetWindowThreadProcessId(System.IntPtr,System.UInt32@)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />