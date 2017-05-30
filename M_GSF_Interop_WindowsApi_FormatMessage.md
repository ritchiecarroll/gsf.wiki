# WindowsApi.FormatMessage Method 
 

Win32 FormatMessage function.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("kernel32.dll")]
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> FormatMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwFlags,
	ref <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> lpSource,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwMessageId,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwLanguageId,
	ref <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> lpBuffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> nSize,
	ref <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> Arguments
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("kernel32.dll">]
Public Shared Function FormatMessage ( 
	dwFlags As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	ByRef lpSource As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>,
	dwMessageId As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	dwLanguageId As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	ByRef lpBuffer As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	nSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	ByRef Arguments As <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>(L"kernel32.dll")]
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> FormatMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwFlags, 
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>% lpSource, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwMessageId, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dwLanguageId, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^% lpBuffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> nSize, 
	<a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a>% Arguments
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/e4takf5s" target="_blank">DllImportAttribute</a>("kernel32.dll")>]
static member FormatMessage : 
        dwFlags : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        lpSource : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> byref * 
        dwMessageId : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        dwLanguageId : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        lpBuffer : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> byref * 
        nSize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        Arguments : <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Interop.WindowsApi.FormatMessage = function(dwFlags, lpSource, dwMessageId, dwLanguageId, lpBuffer, nSize, Arguments);
```


#### Parameters
&nbsp;<dl><dt>dwFlags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="dwFlags"/> documentation for "M:GSF.Interop.WindowsApi.FormatMessage(System.Int32,System.IntPtr@,System.Int32,System.Int32,System.String@,System.Int32,System.IntPtr@)"\]</dd><dt>lpSource</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="lpSource"/> documentation for "M:GSF.Interop.WindowsApi.FormatMessage(System.Int32,System.IntPtr@,System.Int32,System.Int32,System.String@,System.Int32,System.IntPtr@)"\]</dd><dt>dwMessageId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="dwMessageId"/> documentation for "M:GSF.Interop.WindowsApi.FormatMessage(System.Int32,System.IntPtr@,System.Int32,System.Int32,System.String@,System.Int32,System.IntPtr@)"\]</dd><dt>dwLanguageId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="dwLanguageId"/> documentation for "M:GSF.Interop.WindowsApi.FormatMessage(System.Int32,System.IntPtr@,System.Int32,System.Int32,System.String@,System.Int32,System.IntPtr@)"\]</dd><dt>lpBuffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="lpBuffer"/> documentation for "M:GSF.Interop.WindowsApi.FormatMessage(System.Int32,System.IntPtr@,System.Int32,System.Int32,System.String@,System.Int32,System.IntPtr@)"\]</dd><dt>nSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="nSize"/> documentation for "M:GSF.Interop.WindowsApi.FormatMessage(System.Int32,System.IntPtr@,System.Int32,System.Int32,System.String@,System.Int32,System.IntPtr@)"\]</dd><dt>Arguments</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />\[Missing <param name="Arguments"/> documentation for "M:GSF.Interop.WindowsApi.FormatMessage(System.Int32,System.IntPtr@,System.Int32,System.Int32,System.String@,System.Int32,System.IntPtr@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.Interop.WindowsApi.FormatMessage(System.Int32,System.IntPtr@,System.Int32,System.Int32,System.String@,System.Int32,System.IntPtr@)"\]

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi">WindowsApi Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />