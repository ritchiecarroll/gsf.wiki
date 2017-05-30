# LogPublisher.RegisterEvent Method (MessageLevel, MessageFlags, String, Int32, MessageRate, Int32)
 

Initializes an <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> with the provided values.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> RegisterEvent(
	<a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> level,
	<a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> flags,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> eventName,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> stackTraceDepth,
	<a href="T_GSF_Diagnostics_MessageRate">MessageRate</a> messagesPerSecond,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> burstLimit
)
```

**VB**<br />
``` VB
Public Function RegisterEvent ( 
	level As <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a>,
	flags As <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>,
	eventName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	stackTraceDepth As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	messagesPerSecond As <a href="T_GSF_Diagnostics_MessageRate">MessageRate</a>,
	burstLimit As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a>^ RegisterEvent(
	<a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> level, 
	<a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> flags, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ eventName, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> stackTraceDepth, 
	<a href="T_GSF_Diagnostics_MessageRate">MessageRate</a> messagesPerSecond, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> burstLimit
)
```

**F#**<br />
``` F#
member RegisterEvent : 
        level : <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> * 
        flags : <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> * 
        eventName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        stackTraceDepth : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        messagesPerSecond : <a href="T_GSF_Diagnostics_MessageRate">MessageRate</a> * 
        burstLimit : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> 

```

**JavaScript**<br />
``` JavaScript
function RegisterEvent(level, flags, eventName, stackTraceDepth, messagesPerSecond, burstLimit);
```


#### Parameters
&nbsp;<dl><dt>level</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageLevel">GSF.Diagnostics.MessageLevel</a><br />the level of the message</dd><dt>flags</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageFlags">GSF.Diagnostics.MessageFlags</a><br />associated flags</dd><dt>eventName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /></dd><dt>stackTraceDepth</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>messagesPerSecond</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageRate">GSF.Diagnostics.MessageRate</a><br /></dd><dt>burstLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd></dl>

#### Return Value
Type: <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a><br />\[Missing <returns> documentation for "M:GSF.Diagnostics.LogPublisher.RegisterEvent(GSF.Diagnostics.MessageLevel,GSF.Diagnostics.MessageFlags,System.String,System.Int32,GSF.Diagnostics.MessageRate,System.Int32)"\]

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogPublisher">LogPublisher Class</a><br /><a href="Overload_GSF_Diagnostics_LogPublisher_RegisterEvent">RegisterEvent Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />