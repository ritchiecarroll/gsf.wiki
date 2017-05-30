# Mail Constructor (String, String, String)
 

Initializes a new instance of the <a href="T_GSF_Net_Smtp_Mail">Mail</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Net_Smtp">GSF.Net.Smtp</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Mail(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> from,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> toRecipients,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> smtpServer
)
```

**VB**<br />
``` VB
Public Sub New ( 
	from As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	toRecipients As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	smtpServer As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
Mail(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ from, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ toRecipients, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ smtpServer
)
```

**F#**<br />
``` F#
new : 
        from : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        toRecipients : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        smtpServer : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> Mail
```

**JavaScript**<br />
``` JavaScript
GSF.Net.Smtp.Mail = function(from, toRecipients, smtpServer);
```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The e-mail address of the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message sender.</dd><dt>toRecipients</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A comma-separated or semicolon-separated e-mail address list of the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message recipients.</dd><dt>smtpServer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name or IP address of the SMTP server to be used for sending the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Net_Smtp_Mail">Mail Class</a><br /><a href="Overload_GSF_Net_Smtp_Mail__ctor">Mail Overload</a><br /><a href="N_GSF_Net_Smtp">GSF.Net.Smtp Namespace</a><br />