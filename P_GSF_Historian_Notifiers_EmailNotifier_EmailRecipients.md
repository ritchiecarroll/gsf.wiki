# EmailNotifier.EmailRecipients Property 
 

Gets or sets the email addresses (comma or semicolon delimited) where the email messages are to be sent.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> EmailRecipients { get; set; }
```

**VB**<br />
``` VB
Public Property EmailRecipients As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ EmailRecipients {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
member EmailRecipients : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_EmailRecipients();
function set_EmailRecipients(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
Email address can be provided in the <Email Address>:sms format (Example: 123456789@provider.com:sms), to indicate that the reciepient is a mobile device and a very brief email message is to be sent.

## See Also


#### Reference
<a href="T_GSF_Historian_Notifiers_EmailNotifier">EmailNotifier Class</a><br /><a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers Namespace</a><br />