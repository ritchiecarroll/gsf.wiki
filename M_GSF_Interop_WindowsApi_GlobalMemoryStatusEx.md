# WindowsApi.GlobalMemoryStatusEx Method 
 

\[Missing <summary> documentation for "M:GSF.Interop.WindowsApi.GlobalMemoryStatusEx(GSF.Interop.WindowsApi.MEMORYSTATUSEX)"\]

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("kernel32.dll", CharSet = CharSet.Auto, SetLastError = true)]
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> GlobalMemoryStatusEx(
	<a href="T_GSF_Interop_WindowsApi_MEMORYSTATUSEX">WindowsApi.MEMORYSTATUSEX</a> lpBuffer
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("kernel32.dll", CharSet := CharSet.Auto, SetLastError := true>]
Public Shared Function GlobalMemoryStatusEx ( 
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> lpBuffer As <a href="T_GSF_Interop_WindowsApi_MEMORYSTATUSEX">WindowsApi.MEMORYSTATUSEX</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"kernel32.dll", CharSet = CharSet::Auto, SetLastError = true)]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> GlobalMemoryStatusEx(
	[<a href="http://msdn2.microsoft.com/en-us/library/73wbd667" target="_blank">InAttribute</a>] [<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_Interop_WindowsApi_MEMORYSTATUSEX">WindowsApi.MEMORYSTATUSEX</a>^ lpBuffer
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("kernel32.dll", CharSet = CharSet.Auto, SetLastError = true)>]
static member GlobalMemoryStatusEx : 
        lpBuffer : <a href="T_GSF_Interop_WindowsApi_MEMORYSTATUSEX">WindowsApi.MEMORYSTATUSEX</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.GlobalMemoryStatusEx = function(lpBuffer);
```


#### Parameters
&nbsp;<dl><dt>lpBuffer</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_MEMORYSTATUSEX">GSF.Interop.WindowsApi.MEMORYSTATUSEX</a><br />\[Missing <param name="lpBuffer"/> documentation for "M:GSF.Interop.WindowsApi.GlobalMemoryStatusEx(GSF.Interop.WindowsApi.MEMORYSTATUSEX)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.GlobalMemoryStatusEx(GSF.Interop.WindowsApi.MEMORYSTATUSEX)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />