# WindowsApi.GetTokenInformation Method (IntPtr, WindowsApi.TOKEN_INFORMATION_CLASS, WindowsApi.TOKEN_ELEVATION_TYPE, UInt32, UInt32)
 

Win32 GetTokenInformation function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError = true)]
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> GetTokenInformation(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> TokenHandle,
	<a href="T_GSF_Interop_WindowsApi_TOKEN_INFORMATION_CLASS">WindowsApi.TOKEN_INFORMATION_CLASS</a> TokenInformationClass,
	ref <a href="T_GSF_Interop_WindowsApi_TOKEN_ELEVATION_TYPE">WindowsApi.TOKEN_ELEVATION_TYPE</a> TokenInformation,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> TokenInformationLength,
	out <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> ReturnLength
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError := true>]
Public Shared Function GetTokenInformation ( 
	TokenHandle As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	TokenInformationClass As <a href="T_GSF_Interop_WindowsApi_TOKEN_INFORMATION_CLASS">WindowsApi.TOKEN_INFORMATION_CLASS</a>,
	ByRef TokenInformation As <a href="T_GSF_Interop_WindowsApi_TOKEN_ELEVATION_TYPE">WindowsApi.TOKEN_ELEVATION_TYPE</a>,
	TokenInformationLength As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef ReturnLength As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"advapi32.dll", SetLastError = true)]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> GetTokenInformation(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> TokenHandle, 
	<a href="T_GSF_Interop_WindowsApi_TOKEN_INFORMATION_CLASS">WindowsApi.TOKEN_INFORMATION_CLASS</a> TokenInformationClass, 
	<a href="T_GSF_Interop_WindowsApi_TOKEN_ELEVATION_TYPE">WindowsApi.TOKEN_ELEVATION_TYPE</a>% TokenInformation, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> TokenInformationLength, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a>% ReturnLength
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError = true)>]
static member GetTokenInformation : 
        TokenHandle : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> * 
        TokenInformationClass : <a href="T_GSF_Interop_WindowsApi_TOKEN_INFORMATION_CLASS">WindowsApi.TOKEN_INFORMATION_CLASS</a> * 
        TokenInformation : <a href="T_GSF_Interop_WindowsApi_TOKEN_ELEVATION_TYPE">WindowsApi.TOKEN_ELEVATION_TYPE</a> byref * 
        TokenInformationLength : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> * 
        ReturnLength : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.GetTokenInformation = function(TokenHandle, TokenInformationClass, TokenInformation, TokenInformationLength, ReturnLength);
```


#### Parameters
&nbsp;<dl><dt>TokenHandle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="TokenHandle"/> documentation for "M:GSF.Interop.WindowsApi.GetTokenInformation(System.IntPtr,GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS,GSF.Interop.WindowsApi.TOKEN_ELEVATION_TYPE@,System.UInt32,System.UInt32@)"\]</dd><dt>TokenInformationClass</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_TOKEN_INFORMATION_CLASS">GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS</a><br />\[Missing <param name="TokenInformationClass"/> documentation for "M:GSF.Interop.WindowsApi.GetTokenInformation(System.IntPtr,GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS,GSF.Interop.WindowsApi.TOKEN_ELEVATION_TYPE@,System.UInt32,System.UInt32@)"\]</dd><dt>TokenInformation</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_TOKEN_ELEVATION_TYPE">GSF.Interop.WindowsApi.TOKEN_ELEVATION_TYPE</a><br />\[Missing <param name="TokenInformation"/> documentation for "M:GSF.Interop.WindowsApi.GetTokenInformation(System.IntPtr,GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS,GSF.Interop.WindowsApi.TOKEN_ELEVATION_TYPE@,System.UInt32,System.UInt32@)"\]</dd><dt>TokenInformationLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="TokenInformationLength"/> documentation for "M:GSF.Interop.WindowsApi.GetTokenInformation(System.IntPtr,GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS,GSF.Interop.WindowsApi.TOKEN_ELEVATION_TYPE@,System.UInt32,System.UInt32@)"\]</dd><dt>ReturnLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="ReturnLength"/> documentation for "M:GSF.Interop.WindowsApi.GetTokenInformation(System.IntPtr,GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS,GSF.Interop.WindowsApi.TOKEN_ELEVATION_TYPE@,System.UInt32,System.UInt32@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.GetTokenInformation(System.IntPtr,GSF.Interop.WindowsApi.TOKEN_INFORMATION_CLASS,GSF.Interop.WindowsApi.TOKEN_ELEVATION_TYPE@,System.UInt32,System.UInt32@)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="Overload_GSF_Interop_WindowsApi_GetTokenInformation">GetTokenInformation Overload</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />