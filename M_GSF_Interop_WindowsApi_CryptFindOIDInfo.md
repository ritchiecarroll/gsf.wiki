# WindowsApi.CryptFindOIDInfo Method 
 

Win32 CryptFindOIDInfo function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("crypt32.dll", SetLastError = true)]
public static <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> CryptFindOIDInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwKeyType,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> pvKey,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> dwGroupId
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("crypt32.dll", SetLastError := true>]
Public Shared Function CryptFindOIDInfo ( 
	dwKeyType As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	pvKey As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	dwGroupId As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"crypt32.dll", SetLastError = true)]
static <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> CryptFindOIDInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwKeyType, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ pvKey, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> dwGroupId
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("crypt32.dll", SetLastError = true)>]
static member CryptFindOIDInfo : 
        dwKeyType : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        pvKey : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        dwGroupId : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.CryptFindOIDInfo = function(dwKeyType, pvKey, dwGroupId);
```


#### Parameters
&nbsp;<dl><dt>dwKeyType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="dwKeyType"/> documentation for "M:GSF.Interop.WindowsApi.CryptFindOIDInfo(System.Int32,System.String,System.UInt32)"\]</dd><dt>pvKey</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="pvKey"/> documentation for "M:GSF.Interop.WindowsApi.CryptFindOIDInfo(System.Int32,System.String,System.UInt32)"\]</dd><dt>dwGroupId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />\[Missing <param name="dwGroupId"/> documentation for "M:GSF.Interop.WindowsApi.CryptFindOIDInfo(System.Int32,System.String,System.UInt32)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.CryptFindOIDInfo(System.Int32,System.String,System.UInt32)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />