# Mail.ToRecipients Property 
 

Gets or sets the comma-separated or semicolon-separated e-mail address list of the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message recipients.

**Namespace:**&nbsp;<a href="N_GSF_Net_Smtp">GSF.Net.Smtp</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToRecipients { get; set; }
```

**VB**<br />
``` VB
Public Property ToRecipients As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToRecipients {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
member ToRecipients : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ToRecipients();
function set_ToRecipients(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Value being assigned is a null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Net_Smtp_Mail">Mail Class</a><br /><a href="N_GSF_Net_Smtp">GSF.Net.Smtp Namespace</a><br />