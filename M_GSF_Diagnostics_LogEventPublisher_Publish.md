# LogEventPublisher.Publish Method (MessageFlags, String, String, Exception)
 

Raises a log message with the provided data.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Publish(
	<a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> flags,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> message = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> details = null,
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> exception = null
)
```

**VB**<br />
``` VB
Public Sub Publish ( 
	flags As <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>,
	Optional message As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional details As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional exception As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> = Nothing
)
```

**C++**<br />
``` C++
public:
void Publish(
	<a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> flags, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ message = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ details = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ exception = nullptr
)
```

**F#**<br />
``` F#
member Publish : 
        flags : <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> * 
        ?message : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?details : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> 
(* Defaults:
        let _message = defaultArg message null
        let _details = defaultArg details null
        let _exception = defaultArg exception null
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function Publish(flags, message, details, exception);
```


#### Parameters
&nbsp;<dl><dt>flags</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageFlags">GSF.Diagnostics.MessageFlags</a><br />additional flags to set to this log</dd><dt>message (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="message"/> documentation for "M:GSF.Diagnostics.LogEventPublisher.Publish(GSF.Diagnostics.MessageFlags,System.String,System.String,System.Exception)"\]</dd><dt>details (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A long text field with the details of the message.</dd><dt>exception (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />An exception object if one is provided.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher Class</a><br /><a href="Overload_GSF_Diagnostics_LogEventPublisher_Publish">Publish Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />