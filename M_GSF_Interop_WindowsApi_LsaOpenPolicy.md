# WindowsApi.LsaOpenPolicy Method 
 

Win32 LsaOpenPolicy function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll")]
public static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> LsaOpenPolicy(
	ref <a href="T_GSF_Interop_WindowsApi_LSA_UNICODE_STRING">WindowsApi.LSA_UNICODE_STRING</a> SystemName,
	ref <a href="T_GSF_Interop_WindowsApi_LSA_OBJECT_ATTRIBUTES">WindowsApi.LSA_OBJECT_ATTRIBUTES</a> ObjectAttributes,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DesiredAccess,
	out <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> PolicyHandle
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll">]
Public Shared Function LsaOpenPolicy ( 
	ByRef SystemName As <a href="T_GSF_Interop_WindowsApi_LSA_UNICODE_STRING">WindowsApi.LSA_UNICODE_STRING</a>,
	ByRef ObjectAttributes As <a href="T_GSF_Interop_WindowsApi_LSA_OBJECT_ATTRIBUTES">WindowsApi.LSA_OBJECT_ATTRIBUTES</a>,
	DesiredAccess As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef PolicyHandle As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"advapi32.dll")]
static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> LsaOpenPolicy(
	<a href="T_GSF_Interop_WindowsApi_LSA_UNICODE_STRING">WindowsApi.LSA_UNICODE_STRING</a>% SystemName, 
	<a href="T_GSF_Interop_WindowsApi_LSA_OBJECT_ATTRIBUTES">WindowsApi.LSA_OBJECT_ATTRIBUTES</a>% ObjectAttributes, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DesiredAccess, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>% PolicyHandle
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("advapi32.dll")>]
static member LsaOpenPolicy : 
        SystemName : <a href="T_GSF_Interop_WindowsApi_LSA_UNICODE_STRING">WindowsApi.LSA_UNICODE_STRING</a> byref * 
        ObjectAttributes : <a href="T_GSF_Interop_WindowsApi_LSA_OBJECT_ATTRIBUTES">WindowsApi.LSA_OBJECT_ATTRIBUTES</a> byref * 
        DesiredAccess : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        PolicyHandle : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.LsaOpenPolicy = function(SystemName, ObjectAttributes, DesiredAccess, PolicyHandle);
```


#### Parameters
&nbsp;<dl><dt>SystemName</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_LSA_UNICODE_STRING">GSF.Interop.WindowsApi.LSA_UNICODE_STRING</a><br />\[Missing <param name="SystemName"/> documentation for "M:GSF.Interop.WindowsApi.LsaOpenPolicy(GSF.Interop.WindowsApi.LSA_UNICODE_STRING@,GSF.Interop.WindowsApi.LSA_OBJECT_ATTRIBUTES@,System.Int32,System.IntPtr@)"\]</dd><dt>ObjectAttributes</dt><dd>Type: <a href="T_GSF_Interop_WindowsApi_LSA_OBJECT_ATTRIBUTES">GSF.Interop.WindowsApi.LSA_OBJECT_ATTRIBUTES</a><br />\[Missing <param name="ObjectAttributes"/> documentation for "M:GSF.Interop.WindowsApi.LsaOpenPolicy(GSF.Interop.WindowsApi.LSA_UNICODE_STRING@,GSF.Interop.WindowsApi.LSA_OBJECT_ATTRIBUTES@,System.Int32,System.IntPtr@)"\]</dd><dt>DesiredAccess</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="DesiredAccess"/> documentation for "M:GSF.Interop.WindowsApi.LsaOpenPolicy(GSF.Interop.WindowsApi.LSA_UNICODE_STRING@,GSF.Interop.WindowsApi.LSA_OBJECT_ATTRIBUTES@,System.Int32,System.IntPtr@)"\]</dd><dt>PolicyHandle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="PolicyHandle"/> documentation for "M:GSF.Interop.WindowsApi.LsaOpenPolicy(GSF.Interop.WindowsApi.LSA_UNICODE_STRING@,GSF.Interop.WindowsApi.LSA_OBJECT_ATTRIBUTES@,System.Int32,System.IntPtr@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.LsaOpenPolicy(GSF.Interop.WindowsApi.LSA_UNICODE_STRING@,GSF.Interop.WindowsApi.LSA_OBJECT_ATTRIBUTES@,System.Int32,System.IntPtr@)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />