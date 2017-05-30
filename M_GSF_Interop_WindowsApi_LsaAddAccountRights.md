# WindowsApi.LsaAddAccountRights Method 
 

Win32 LsaAddAccountRights function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError = true)]
public static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> LsaAddAccountRights(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> PolicyHandle,
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> AccountSid,
	<a href="T_GSF_Interop_WindowsApi_LSA_UNICODE_STRING">WindowsApi.LSA_UNICODE_STRING</a>[] UserRights,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> CountOfRights
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError := true>]
Public Shared Function LsaAddAccountRights ( 
	PolicyHandle As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	AccountSid As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	UserRights As <a href="T_GSF_Interop_WindowsApi_LSA_UNICODE_STRING">WindowsApi.LSA_UNICODE_STRING</a>(),
	CountOfRights As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"advapi32.dll", SetLastError = true)]
static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> LsaAddAccountRights(
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> PolicyHandle, 
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> AccountSid, 
	array<<a href="T_GSF_Interop_WindowsApi_LSA_UNICODE_STRING">WindowsApi.LSA_UNICODE_STRING</a>>^ UserRights, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> CountOfRights
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll", SetLastError = true)>]
static member LsaAddAccountRights : 
        PolicyHandle : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> * 
        AccountSid : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> * 
        UserRights : <a href="T_GSF_Interop_WindowsApi_LSA_UNICODE_STRING">WindowsApi.LSA_UNICODE_STRING</a>[] * 
        CountOfRights : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.LsaAddAccountRights = function(PolicyHandle, AccountSid, UserRights, CountOfRights);
```


#### Parameters
&nbsp;<dl><dt>PolicyHandle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="PolicyHandle"/> documentation for "M:GSF.Interop.WindowsApi.LsaAddAccountRights(System.IntPtr,System.IntPtr,GSF.Interop.WindowsApi.LSA_UNICODE_STRING[],System.UInt32)"\]</dd><dt>AccountSid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="AccountSid"/> documentation for "M:GSF.Interop.WindowsApi.LsaAddAccountRights(System.IntPtr,System.IntPtr,GSF.Interop.WindowsApi.LSA_UNICODE_STRING[],System.UInt32)"\]</dd><dt>UserRights</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_LSA_UNICODE_STRING">GSF.Interop.WindowsApi.LSA_UNICODE_STRING</a>[]<br />\[Missing <param name="UserRights"/> documentation for "M:GSF.Interop.WindowsApi.LsaAddAccountRights(System.IntPtr,System.IntPtr,GSF.Interop.WindowsApi.LSA_UNICODE_STRING[],System.UInt32)"\]</dd><dt>CountOfRights</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="CountOfRights"/> documentation for "M:GSF.Interop.WindowsApi.LsaAddAccountRights(System.IntPtr,System.IntPtr,GSF.Interop.WindowsApi.LSA_UNICODE_STRING[],System.UInt32)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.LsaAddAccountRights(System.IntPtr,System.IntPtr,GSF.Interop.WindowsApi.LSA_UNICODE_STRING[],System.UInt32)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />