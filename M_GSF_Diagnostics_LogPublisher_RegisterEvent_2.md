# LogPublisher.RegisterEvent Method (MessageLevel, String)
 

Initializes an <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> with the provided values.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> RegisterEvent(
	<a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> level,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> eventName
)
```

**VB**<br />
``` VB
Public Function RegisterEvent ( 
	level As <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a>,
	eventName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a>^ RegisterEvent(
	<a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> level, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ eventName
)
```

**F#**<br />
``` F#
member RegisterEvent : 
        level : <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> * 
        eventName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> 

```

**JavaScript**<br />
``` JavaScript
function RegisterEvent(level, eventName);
```


#### Parameters
&nbsp;<dl><dt>level</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageLevel">GSF.Diagnostics.MessageLevel</a><br />the level of the message and associated flags if any</dd><dt>eventName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />the name of the event.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a><br />\[Missing <returns> documentation for "M:GSF.Diagnostics.LogPublisher.RegisterEvent(GSF.Diagnostics.MessageLevel,System.String)"\]

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogPublisher">LogPublisher Class</a><br /><a href="Overload_GSF_Diagnostics_LogPublisher_RegisterEvent">RegisterEvent Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />