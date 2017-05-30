# LogPublisher.Publish Method (MessageLevel, MessageFlags, String, String, String, Exception)
 

Raises a log message with the provided data.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Publish(
	<a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> level,
	<a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> flags,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> eventName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> message = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> details = null,
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> exception = null
)
```

**VB**<br />
``` VB
Public Sub Publish ( 
	level As <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a>,
	flags As <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>,
	eventName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional message As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional details As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional exception As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> = Nothing
)
```

**C++**<br />
``` C++
public:
void Publish(
	<a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> level, 
	<a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> flags, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ eventName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ message = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ details = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ exception = nullptr
)
```

**F#**<br />
``` F#
member Publish : 
        level : <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> * 
        flags : <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> * 
        eventName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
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
function Publish(level, flags, eventName, message, details, exception);
```


#### Parameters
&nbsp;<dl><dt>level</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageLevel">GSF.Diagnostics.MessageLevel</a><br />the level of the message</dd><dt>flags</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageFlags">GSF.Diagnostics.MessageFlags</a><br />associated flags</dd><dt>eventName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A short name about what this message is detailing. Typically this will be a few words.</dd><dt>message (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A longer message than  giving more specifics about the actual message. Typically, this will be up to 1 line of text.</dd><dt>details (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A long text field with the details of the message.</dd><dt>exception (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />An exception object if one is provided.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogPublisher">LogPublisher Class</a><br /><a href="Overload_GSF_Diagnostics_LogPublisher_Publish">Publish Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />