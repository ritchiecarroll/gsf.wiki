# WindowsApi.ChangeServiceConfig2 Method (IntPtr, Int32, WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG)
 

Win32 ChangeServiceConfig2 function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError = true)]
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ChangeServiceConfig2(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> hService,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwInfoLevel,
	ref <a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_FLAG">WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG</a> lpInfo
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError := true>]
Public Shared Function ChangeServiceConfig2 ( 
	hService As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	dwInfoLevel As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	ByRef lpInfo As <a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_FLAG">WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"advapi32.dll", SetLastError = true)]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ChangeServiceConfig2(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> hService, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwInfoLevel, 
	<a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_FLAG">WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG</a>% lpInfo
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError = true)>]
static member ChangeServiceConfig2 : 
        hService : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> * 
        dwInfoLevel : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        lpInfo : <a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_FLAG">WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.ChangeServiceConfig2 = function(hService, dwInfoLevel, lpInfo);
```


#### Parameters
&nbsp;<dl><dt>hService</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="hService"/> documentation for "M:GSF.Interop.WindowsApi.ChangeServiceConfig2(System.IntPtr,System.Int32,GSF.Interop.WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG@)"\]</dd><dt>dwInfoLevel</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="dwInfoLevel"/> documentation for "M:GSF.Interop.WindowsApi.ChangeServiceConfig2(System.IntPtr,System.Int32,GSF.Interop.WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG@)"\]</dd><dt>lpInfo</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_FLAG">GSF.Interop.WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG</a><br />\[Missing <param name="lpInfo"/> documentation for "M:GSF.Interop.WindowsApi.ChangeServiceConfig2(System.IntPtr,System.Int32,GSF.Interop.WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.ChangeServiceConfig2(System.IntPtr,System.Int32,GSF.Interop.WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG@)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="Overload_GSF_Interop_WindowsApi_ChangeServiceConfig2">ChangeServiceConfig2 Overload</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />