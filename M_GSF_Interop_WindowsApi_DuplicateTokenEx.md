# WindowsApi.DuplicateTokenEx Method (IntPtr, UInt32, WindowsApi.SECURITY_ATTRIBUTES, WindowsApi.SECURITY_IMPERSONATION_LEVEL, WindowsApi.TOKEN_TYPE, IntPtr)
 

Win32 DuplicateTokenEx function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", CharSet = CharSet.Auto, SetLastError = true)]
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> DuplicateTokenEx(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> hExistingToken,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> dwDesiredAccess,
	ref <a href="T_GSF_Interop_WindowsApi_SECURITY_ATTRIBUTES">WindowsApi.SECURITY_ATTRIBUTES</a> lpTokenAttributes,
	<a href="T_GSF_Interop_WindowsApi_SECURITY_IMPERSONATION_LEVEL">WindowsApi.SECURITY_IMPERSONATION_LEVEL</a> ImpersonationLevel,
	<a href="T_GSF_Interop_WindowsApi_TOKEN_TYPE">WindowsApi.TOKEN_TYPE</a> TokenType,
	out <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> phNewToken
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", CharSet := CharSet.Auto, SetLastError := true>]
Public Shared Function DuplicateTokenEx ( 
	hExistingToken As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	dwDesiredAccess As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	ByRef lpTokenAttributes As <a href="T_GSF_Interop_WindowsApi_SECURITY_ATTRIBUTES">WindowsApi.SECURITY_ATTRIBUTES</a>,
	ImpersonationLevel As <a href="T_GSF_Interop_WindowsApi_SECURITY_IMPERSONATION_LEVEL">WindowsApi.SECURITY_IMPERSONATION_LEVEL</a>,
	TokenType As <a href="T_GSF_Interop_WindowsApi_TOKEN_TYPE">WindowsApi.TOKEN_TYPE</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef phNewToken As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"advapi32.dll", CharSet = CharSet::Auto, SetLastError = true)]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> DuplicateTokenEx(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> hExistingToken, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> dwDesiredAccess, 
	<a href="T_GSF_Interop_WindowsApi_SECURITY_ATTRIBUTES">WindowsApi.SECURITY_ATTRIBUTES</a>% lpTokenAttributes, 
	<a href="T_GSF_Interop_WindowsApi_SECURITY_IMPERSONATION_LEVEL">WindowsApi.SECURITY_IMPERSONATION_LEVEL</a> ImpersonationLevel, 
	<a href="T_GSF_Interop_WindowsApi_TOKEN_TYPE">WindowsApi.TOKEN_TYPE</a> TokenType, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>% phNewToken
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", CharSet = CharSet.Auto, SetLastError = true)>]
static member DuplicateTokenEx : 
        hExistingToken : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> * 
        dwDesiredAccess : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> * 
        lpTokenAttributes : <a href="T_GSF_Interop_WindowsApi_SECURITY_ATTRIBUTES">WindowsApi.SECURITY_ATTRIBUTES</a> byref * 
        ImpersonationLevel : <a href="T_GSF_Interop_WindowsApi_SECURITY_IMPERSONATION_LEVEL">WindowsApi.SECURITY_IMPERSONATION_LEVEL</a> * 
        TokenType : <a href="T_GSF_Interop_WindowsApi_TOKEN_TYPE">WindowsApi.TOKEN_TYPE</a> * 
        phNewToken : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.DuplicateTokenEx = function(hExistingToken, dwDesiredAccess, lpTokenAttributes, ImpersonationLevel, TokenType, phNewToken);
```


#### Parameters
&nbsp;<dl><dt>hExistingToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="hExistingToken"/> documentation for "M:GSF.Interop.WindowsApi.DuplicateTokenEx(System.IntPtr,System.UInt32,GSF.Interop.WindowsApi.SECURITY_ATTRIBUTES@,GSF.Interop.WindowsApi.SECURITY_IMPERSONATION_LEVEL,GSF.Interop.WindowsApi.TOKEN_TYPE,System.IntPtr@)"\]</dd><dt>dwDesiredAccess</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="dwDesiredAccess"/> documentation for "M:GSF.Interop.WindowsApi.DuplicateTokenEx(System.IntPtr,System.UInt32,GSF.Interop.WindowsApi.SECURITY_ATTRIBUTES@,GSF.Interop.WindowsApi.SECURITY_IMPERSONATION_LEVEL,GSF.Interop.WindowsApi.TOKEN_TYPE,System.IntPtr@)"\]</dd><dt>lpTokenAttributes</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_SECURITY_ATTRIBUTES">GSF.Interop.WindowsApi.SECURITY_ATTRIBUTES</a><br />\[Missing <param name="lpTokenAttributes"/> documentation for "M:GSF.Interop.WindowsApi.DuplicateTokenEx(System.IntPtr,System.UInt32,GSF.Interop.WindowsApi.SECURITY_ATTRIBUTES@,GSF.Interop.WindowsApi.SECURITY_IMPERSONATION_LEVEL,GSF.Interop.WindowsApi.TOKEN_TYPE,System.IntPtr@)"\]</dd><dt>ImpersonationLevel</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_SECURITY_IMPERSONATION_LEVEL">GSF.Interop.WindowsApi.SECURITY_IMPERSONATION_LEVEL</a><br />\[Missing <param name="ImpersonationLevel"/> documentation for "M:GSF.Interop.WindowsApi.DuplicateTokenEx(System.IntPtr,System.UInt32,GSF.Interop.WindowsApi.SECURITY_ATTRIBUTES@,GSF.Interop.WindowsApi.SECURITY_IMPERSONATION_LEVEL,GSF.Interop.WindowsApi.TOKEN_TYPE,System.IntPtr@)"\]</dd><dt>TokenType</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_TOKEN_TYPE">GSF.Interop.WindowsApi.TOKEN_TYPE</a><br />\[Missing <param name="TokenType"/> documentation for "M:GSF.Interop.WindowsApi.DuplicateTokenEx(System.IntPtr,System.UInt32,GSF.Interop.WindowsApi.SECURITY_ATTRIBUTES@,GSF.Interop.WindowsApi.SECURITY_IMPERSONATION_LEVEL,GSF.Interop.WindowsApi.TOKEN_TYPE,System.IntPtr@)"\]</dd><dt>phNewToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="phNewToken"/> documentation for "M:GSF.Interop.WindowsApi.DuplicateTokenEx(System.IntPtr,System.UInt32,GSF.Interop.WindowsApi.SECURITY_ATTRIBUTES@,GSF.Interop.WindowsApi.SECURITY_IMPERSONATION_LEVEL,GSF.Interop.WindowsApi.TOKEN_TYPE,System.IntPtr@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.DuplicateTokenEx(System.IntPtr,System.UInt32,GSF.Interop.WindowsApi.SECURITY_ATTRIBUTES@,GSF.Interop.WindowsApi.SECURITY_IMPERSONATION_LEVEL,GSF.Interop.WindowsApi.TOKEN_TYPE,System.IntPtr@)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="Overload_GSF_Interop_WindowsApi_DuplicateTokenEx">DuplicateTokenEx Overload</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />