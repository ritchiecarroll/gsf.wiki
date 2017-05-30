# Logger.AppendStackMessages Method (String, String)
 

Temporarily appends data to the thread's stack so the data can be propagated to any messages generated on this thread. Be sure to call Dispose on the returned object to remove this from the stack.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> AppendStackMessages(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> key,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value
)
```

**VB**<br />
``` VB
Public Shared Function AppendStackMessages ( 
	key As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>^ AppendStackMessages(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ key, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value
)
```

**F#**<br />
``` F#
static member AppendStackMessages : 
        key : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.Logger.AppendStackMessages = function(key, value);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="key"/> documentation for "M:GSF.Diagnostics.Logger.AppendStackMessages(System.String,System.String)"\]</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="value"/> documentation for "M:GSF.Diagnostics.Logger.AppendStackMessages(System.String,System.String)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br />\[Missing <returns> documentation for "M:GSF.Diagnostics.Logger.AppendStackMessages(System.String,System.String)"\]

## See Also


#### Reference
<a href="T_GSF_Diagnostics_Logger">Logger Class</a><br /><a href="Overload_GSF_Diagnostics_Logger_AppendStackMessages">AppendStackMessages Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />