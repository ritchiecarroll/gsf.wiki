# WindowsApi.AdjustTokenPrivileges Method 
 

Win32 AdjustTokenPrivileges function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError = true)]
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AdjustTokenPrivileges(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> TokenHandle,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> DisableAllPrivileges,
	ref <a href="T_GSF_Interop_WindowsApi_TOKEN_PRIVILEGES">WindowsApi.TOKEN_PRIVILEGES</a> NewState,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BufferLength,
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> PreviousState,
	ref <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ReturnLength
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError := true>]
Public Shared Function AdjustTokenPrivileges ( 
	TokenHandle As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	DisableAllPrivileges As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	ByRef NewState As <a href="T_GSF_Interop_WindowsApi_TOKEN_PRIVILEGES">WindowsApi.TOKEN_PRIVILEGES</a>,
	BufferLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	PreviousState As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	ByRef ReturnLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"advapi32.dll", SetLastError = true)]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AdjustTokenPrivileges(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> TokenHandle, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> DisableAllPrivileges, 
	<a href="T_GSF_Interop_WindowsApi_TOKEN_PRIVILEGES">WindowsApi.TOKEN_PRIVILEGES</a>% NewState, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BufferLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> PreviousState, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% ReturnLength
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError = true)>]
static member AdjustTokenPrivileges : 
        TokenHandle : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> * 
        DisableAllPrivileges : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        NewState : <a href="T_GSF_Interop_WindowsApi_TOKEN_PRIVILEGES">WindowsApi.TOKEN_PRIVILEGES</a> byref * 
        BufferLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        PreviousState : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> * 
        ReturnLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.AdjustTokenPrivileges = function(TokenHandle, DisableAllPrivileges, NewState, BufferLength, PreviousState, ReturnLength);
```


#### Parameters
&nbsp;<dl><dt>TokenHandle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="TokenHandle"/> documentation for "M:GSF.Interop.WindowsApi.AdjustTokenPrivileges(System.IntPtr,System.Boolean,GSF.Interop.WindowsApi.TOKEN_PRIVILEGES@,System.Int32,System.IntPtr,System.Int32@)"\]</dd><dt>DisableAllPrivileges</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="DisableAllPrivileges"/> documentation for "M:GSF.Interop.WindowsApi.AdjustTokenPrivileges(System.IntPtr,System.Boolean,GSF.Interop.WindowsApi.TOKEN_PRIVILEGES@,System.Int32,System.IntPtr,System.Int32@)"\]</dd><dt>NewState</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_TOKEN_PRIVILEGES">GSF.Interop.WindowsApi.TOKEN_PRIVILEGES</a><br />\[Missing <param name="NewState"/> documentation for "M:GSF.Interop.WindowsApi.AdjustTokenPrivileges(System.IntPtr,System.Boolean,GSF.Interop.WindowsApi.TOKEN_PRIVILEGES@,System.Int32,System.IntPtr,System.Int32@)"\]</dd><dt>BufferLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="BufferLength"/> documentation for "M:GSF.Interop.WindowsApi.AdjustTokenPrivileges(System.IntPtr,System.Boolean,GSF.Interop.WindowsApi.TOKEN_PRIVILEGES@,System.Int32,System.IntPtr,System.Int32@)"\]</dd><dt>PreviousState</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="PreviousState"/> documentation for "M:GSF.Interop.WindowsApi.AdjustTokenPrivileges(System.IntPtr,System.Boolean,GSF.Interop.WindowsApi.TOKEN_PRIVILEGES@,System.Int32,System.IntPtr,System.Int32@)"\]</dd><dt>ReturnLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="ReturnLength"/> documentation for "M:GSF.Interop.WindowsApi.AdjustTokenPrivileges(System.IntPtr,System.Boolean,GSF.Interop.WindowsApi.TOKEN_PRIVILEGES@,System.Int32,System.IntPtr,System.Int32@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.AdjustTokenPrivileges(System.IntPtr,System.Boolean,GSF.Interop.WindowsApi.TOKEN_PRIVILEGES@,System.Int32,System.IntPtr,System.Int32@)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />