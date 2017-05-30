# WindowsApi.CreateProcessWithTokenW Method 
 

Win32 CreateProcessWithTokenW function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32", CharSet = CharSet.Unicode, SetLastError = true)]
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CreateProcessWithTokenW(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> hToken,
	<a href="T_GSF_Interop_WindowsApi_LogonFlags">WindowsApi.LogonFlags</a> dwLogonFlags,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> lpApplicationName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> lpCommandLine,
	<a href="T_GSF_Interop_WindowsApi_CreationFlags">WindowsApi.CreationFlags</a> dwCreationFlags,
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> lpEnvironment,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> lpCurrentDirectory,
	ref <a href="T_GSF_Interop_WindowsApi_STARTUPINFO">WindowsApi.STARTUPINFO</a> lpStartupInfo,
	out <a href="T_GSF_Interop_WindowsApi_PROCESS_INFORMATION">WindowsApi.PROCESS_INFORMATION</a> lpProcessInformation
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32", CharSet := CharSet.Unicode, SetLastError := true>]
Public Shared Function CreateProcessWithTokenW ( 
	hToken As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	dwLogonFlags As <a href="T_GSF_Interop_WindowsApi_LogonFlags">WindowsApi.LogonFlags</a>,
	lpApplicationName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	lpCommandLine As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	dwCreationFlags As <a href="T_GSF_Interop_WindowsApi_CreationFlags">WindowsApi.CreationFlags</a>,
	lpEnvironment As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	lpCurrentDirectory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ByRef lpStartupInfo As <a href="T_GSF_Interop_WindowsApi_STARTUPINFO">WindowsApi.STARTUPINFO</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef lpProcessInformation As <a href="T_GSF_Interop_WindowsApi_PROCESS_INFORMATION">WindowsApi.PROCESS_INFORMATION</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"advapi32", CharSet = CharSet::Unicode, SetLastError = true)]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CreateProcessWithTokenW(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> hToken, 
	<a href="T_GSF_Interop_WindowsApi_LogonFlags">WindowsApi.LogonFlags</a> dwLogonFlags, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ lpApplicationName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ lpCommandLine, 
	<a href="T_GSF_Interop_WindowsApi_CreationFlags">WindowsApi.CreationFlags</a> dwCreationFlags, 
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> lpEnvironment, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ lpCurrentDirectory, 
	[<a href="http://msdn2.microsoft.com/en-us/library/73wbd667" target="_blank">InAttribute</a>] <a href="T_GSF_Interop_WindowsApi_STARTUPINFO">WindowsApi.STARTUPINFO</a>% lpStartupInfo, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_Interop_WindowsApi_PROCESS_INFORMATION">WindowsApi.PROCESS_INFORMATION</a>% lpProcessInformation
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32", CharSet = CharSet.Unicode, SetLastError = true)>]
static member CreateProcessWithTokenW : 
        hToken : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> * 
        dwLogonFlags : <a href="T_GSF_Interop_WindowsApi_LogonFlags">WindowsApi.LogonFlags</a> * 
        lpApplicationName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        lpCommandLine : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        dwCreationFlags : <a href="T_GSF_Interop_WindowsApi_CreationFlags">WindowsApi.CreationFlags</a> * 
        lpEnvironment : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> * 
        lpCurrentDirectory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        lpStartupInfo : <a href="T_GSF_Interop_WindowsApi_STARTUPINFO">WindowsApi.STARTUPINFO</a> byref * 
        lpProcessInformation : <a href="T_GSF_Interop_WindowsApi_PROCESS_INFORMATION">WindowsApi.PROCESS_INFORMATION</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.CreateProcessWithTokenW = function(hToken, dwLogonFlags, lpApplicationName, lpCommandLine, dwCreationFlags, lpEnvironment, lpCurrentDirectory, lpStartupInfo, lpProcessInformation);
```


#### Parameters
&nbsp;<dl><dt>hToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="hToken"/> documentation for "M:GSF.Interop.WindowsApi.CreateProcessWithTokenW(System.IntPtr,GSF.Interop.WindowsApi.LogonFlags,System.String,System.String,GSF.Interop.WindowsApi.CreationFlags,System.IntPtr,System.String,GSF.Interop.WindowsApi.STARTUPINFO@,GSF.Interop.WindowsApi.PROCESS_INFORMATION@)"\]</dd><dt>dwLogonFlags</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_LogonFlags">GSF.Interop.WindowsApi.LogonFlags</a><br />\[Missing <param name="dwLogonFlags"/> documentation for "M:GSF.Interop.WindowsApi.CreateProcessWithTokenW(System.IntPtr,GSF.Interop.WindowsApi.LogonFlags,System.String,System.String,GSF.Interop.WindowsApi.CreationFlags,System.IntPtr,System.String,GSF.Interop.WindowsApi.STARTUPINFO@,GSF.Interop.WindowsApi.PROCESS_INFORMATION@)"\]</dd><dt>lpApplicationName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="lpApplicationName"/> documentation for "M:GSF.Interop.WindowsApi.CreateProcessWithTokenW(System.IntPtr,GSF.Interop.WindowsApi.LogonFlags,System.String,System.String,GSF.Interop.WindowsApi.CreationFlags,System.IntPtr,System.String,GSF.Interop.WindowsApi.STARTUPINFO@,GSF.Interop.WindowsApi.PROCESS_INFORMATION@)"\]</dd><dt>lpCommandLine</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="lpCommandLine"/> documentation for "M:GSF.Interop.WindowsApi.CreateProcessWithTokenW(System.IntPtr,GSF.Interop.WindowsApi.LogonFlags,System.String,System.String,GSF.Interop.WindowsApi.CreationFlags,System.IntPtr,System.String,GSF.Interop.WindowsApi.STARTUPINFO@,GSF.Interop.WindowsApi.PROCESS_INFORMATION@)"\]</dd><dt>dwCreationFlags</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_CreationFlags">GSF.Interop.WindowsApi.CreationFlags</a><br />\[Missing <param name="dwCreationFlags"/> documentation for "M:GSF.Interop.WindowsApi.CreateProcessWithTokenW(System.IntPtr,GSF.Interop.WindowsApi.LogonFlags,System.String,System.String,GSF.Interop.WindowsApi.CreationFlags,System.IntPtr,System.String,GSF.Interop.WindowsApi.STARTUPINFO@,GSF.Interop.WindowsApi.PROCESS_INFORMATION@)"\]</dd><dt>lpEnvironment</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="lpEnvironment"/> documentation for "M:GSF.Interop.WindowsApi.CreateProcessWithTokenW(System.IntPtr,GSF.Interop.WindowsApi.LogonFlags,System.String,System.String,GSF.Interop.WindowsApi.CreationFlags,System.IntPtr,System.String,GSF.Interop.WindowsApi.STARTUPINFO@,GSF.Interop.WindowsApi.PROCESS_INFORMATION@)"\]</dd><dt>lpCurrentDirectory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="lpCurrentDirectory"/> documentation for "M:GSF.Interop.WindowsApi.CreateProcessWithTokenW(System.IntPtr,GSF.Interop.WindowsApi.LogonFlags,System.String,System.String,GSF.Interop.WindowsApi.CreationFlags,System.IntPtr,System.String,GSF.Interop.WindowsApi.STARTUPINFO@,GSF.Interop.WindowsApi.PROCESS_INFORMATION@)"\]</dd><dt>lpStartupInfo</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_STARTUPINFO">GSF.Interop.WindowsApi.STARTUPINFO</a><br />\[Missing <param name="lpStartupInfo"/> documentation for "M:GSF.Interop.WindowsApi.CreateProcessWithTokenW(System.IntPtr,GSF.Interop.WindowsApi.LogonFlags,System.String,System.String,GSF.Interop.WindowsApi.CreationFlags,System.IntPtr,System.String,GSF.Interop.WindowsApi.STARTUPINFO@,GSF.Interop.WindowsApi.PROCESS_INFORMATION@)"\]</dd><dt>lpProcessInformation</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_PROCESS_INFORMATION">GSF.Interop.WindowsApi.PROCESS_INFORMATION</a><br />\[Missing <param name="lpProcessInformation"/> documentation for "M:GSF.Interop.WindowsApi.CreateProcessWithTokenW(System.IntPtr,GSF.Interop.WindowsApi.LogonFlags,System.String,System.String,GSF.Interop.WindowsApi.CreationFlags,System.IntPtr,System.String,GSF.Interop.WindowsApi.STARTUPINFO@,GSF.Interop.WindowsApi.PROCESS_INFORMATION@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.CreateProcessWithTokenW(System.IntPtr,GSF.Interop.WindowsApi.LogonFlags,System.String,System.String,GSF.Interop.WindowsApi.CreationFlags,System.IntPtr,System.String,GSF.Interop.WindowsApi.STARTUPINFO@,GSF.Interop.WindowsApi.PROCESS_INFORMATION@)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />