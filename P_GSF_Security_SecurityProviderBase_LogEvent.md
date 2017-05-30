# SecurityProviderBase.LogEvent Property 
 

Gets or sets the <a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a> to use for logging security events for the <a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a> implementation.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a> LogEvent { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property LogEvent As <a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a>^ LogEvent {
	<a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a>^ get ();
	void set (<a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a>^ value);
}
```

**F#**<br />
``` F#
abstract LogEvent : <a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a> with get, set
override LogEvent : <a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_LogEvent();
function set_LogEvent(value);
```


#### Property Value
Type: <a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a>

#### Implements
<a href="P_GSF_Security_ISecurityProvider_LogEvent">ISecurityProvider.LogEvent</a><br />

## Remarks
Set LogEvent to `null` to use default handler, i.e., <a href="http://msdn2.microsoft.com/en-us/library/e29k5ebc" target="_blank">WriteEntry(String, String, EventLogEntryType, Int32)</a>.

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />