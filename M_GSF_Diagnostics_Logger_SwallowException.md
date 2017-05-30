# Logger.SwallowException Method 
 

Logs that a first chance exception was intentionally not handled for the provided reason. In the LogFileViewer it will filter messages differently if it was indicated that they were swallowed.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void SwallowException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> ex,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> message = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> details = null,
	<a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> additionalFlags = <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>.None
)
```

**VB**<br />
``` VB
Public Shared Sub SwallowException ( 
	ex As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>,
	Optional message As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional details As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional additionalFlags As <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> = <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>.None
)
```

**C++**<br />
``` C++
public:
static void SwallowException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ ex, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ message = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ details = nullptr, 
	<a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> additionalFlags = <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>::None
)
```

**F#**<br />
``` F#
static member SwallowException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> * 
        ?message : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?details : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?additionalFlags : <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> 
(* Defaults:
        let _message = defaultArg message null
        let _details = defaultArg details null
        let _additionalFlags = defaultArg additionalFlags <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>.None
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.Logger.SwallowException = function(ex, message, details, additionalFlags);
```


#### Parameters
&nbsp;<dl><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />the exception that was swallowed</dd><dt>message (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />message to include, such as a reason why it was swallowed.</dd><dt>details (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />additional details.</dd><dt>additionalFlags (Optional)</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageFlags">GSF.Diagnostics.MessageFlags</a><br />additional flags that can be set with this swallowed exception.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_Logger">Logger Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />