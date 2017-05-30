# Mail.Send Method (String, String, String, String, String, String, Boolean, String, String)
 

Sends a <a href="T_GSF_Net_Smtp_Mail">Mail</a> message.

**Namespace:**&nbsp;<a href="N_GSF_Net_Smtp">GSF.Net.Smtp</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Send(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> from,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> toRecipients,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ccRecipients,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> bccRecipients,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> subject,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> body,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isBodyHtml,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> attachments,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> smtpServer
)
```

**VB**<br />
``` VB
Public Shared Sub Send ( 
	from As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	toRecipients As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ccRecipients As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	bccRecipients As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	subject As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	body As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	isBodyHtml As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	attachments As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	smtpServer As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
static void Send(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ from, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ toRecipients, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ccRecipients, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ bccRecipients, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ subject, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ body, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isBodyHtml, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ attachments, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ smtpServer
)
```

**F#**<br />
``` F#
static member Send : 
        from : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        toRecipients : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ccRecipients : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        bccRecipients : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        subject : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        body : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        isBodyHtml : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        attachments : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        smtpServer : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Net.Smtp.Mail.Send = function(from, toRecipients, ccRecipients, bccRecipients, subject, body, isBodyHtml, attachments, smtpServer);
```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The e-mail address of the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message sender.</dd><dt>toRecipients</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A comma-separated or semicolon-separated e-mail address list of the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message recipients.</dd><dt>ccRecipients</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A comma-separated or semicolon-separated e-mail address list of the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message carbon copy (CC) recipients.</dd><dt>bccRecipients</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A comma-separated or semicolon-separated e-mail address list of the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message blank carbon copy (BCC) recipients.</dd><dt>subject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The subject of the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message.</dd><dt>body</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The body of the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message.</dd><dt>isBodyHtml</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message body is to be formated as HTML; otherwise false.</dd><dt>attachments</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A comma-separated or semicolon-separated list of file names to be attached to the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message.</dd><dt>smtpServer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name or IP address of the SMTP server to be used for sending the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Net_Smtp_Mail">Mail Class</a><br /><a href="Overload_GSF_Net_Smtp_Mail_Send">Send Overload</a><br /><a href="N_GSF_Net_Smtp">GSF.Net.Smtp Namespace</a><br />