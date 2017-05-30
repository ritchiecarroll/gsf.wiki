# Mail Class
 

A wrapper class to the <a href="http://msdn2.microsoft.com/en-us/library/8t22a8ww" target="_blank">MailMessage</a> class that simplifies sending mail messages.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Net.Smtp.Mail<br />
**Namespace:**&nbsp;<a href="N_GSF_Net_Smtp">GSF.Net.Smtp</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class Mail : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Class Mail
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class Mail : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type Mail =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Net.Smtp.Mail = function();

Type.createClass(
	'GSF.Net.Smtp.Mail',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The Mail type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Smtp_Mail__ctor">Mail()</a></td><td>
Initializes a new instance of the Mail class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Smtp_Mail__ctor_1">Mail(String)</a></td><td>
Initializes a new instance of the Mail class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Smtp_Mail__ctor_2">Mail(String, String)</a></td><td>
Initializes a new instance of the Mail class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Smtp_Mail__ctor_3">Mail(String, String, String)</a></td><td>
Initializes a new instance of the Mail class.</td></tr></table>&nbsp;
<a href="#mail-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_Attachments">Attachments</a></td><td>
Gets or sets the comma-separated or semicolon-separated list of file names to be attached to the Mail message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_BccRecipients">BccRecipients</a></td><td>
Gets or sets the comma-separated or semicolon-separated e-mail address list of the Mail message blank carbon copy (BCC) recipients.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_Body">Body</a></td><td>
Gets or sets the body of the Mail message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_CcRecipients">CcRecipients</a></td><td>
Gets or sets the comma-separated or semicolon-separated e-mail address list of the Mail message carbon copy (CC) recipients.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_Client">Client</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/4971yhhc" target="_blank">SmtpClient</a> object used for sending the Mail message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_EnableSSL">EnableSSL</a></td><td>
Gets or sets the flag that determines whether to use SSL when communicating with the SMTP server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_From">From</a></td><td>
Gets or sets the e-mail address of the Mail message sender.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_IsBodyHtml">IsBodyHtml</a></td><td>
Gets or sets a boolean value that indicating whether the Mail message <a href="P_GSF_Net_Smtp_Mail_Body">Body</a> is to be formatted as HTML.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_Password">Password</a></td><td>
Gets or sets the password used to authenticate to the SMTP server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_SecurePassword">SecurePassword</a></td><td>
Gets or sets the password used to authenticate to the SMTP server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_SmtpServer">SmtpServer</a></td><td>
Gets or sets the name or IP address of the SMTP server to be used for sending the Mail message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_Subject">Subject</a></td><td>
Gets or sets the subject of the Mail message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_ToRecipients">ToRecipients</a></td><td>
Gets or sets the comma-separated or semicolon-separated e-mail address list of the Mail message recipients.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Smtp_Mail_Username">Username</a></td><td>
Gets or sets the username used to authenticate to the SMTP server.</td></tr></table>&nbsp;
<a href="#mail-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Smtp_Mail_Dispose">Dispose()</a></td><td>
Releases all the resources used by the Mail object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Net_Smtp_Mail_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the Mail object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Net_Smtp_Mail_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the Mail object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Smtp_Mail_Send">Send()</a></td><td>
Send the Mail message with <a href="P_GSF_Net_Smtp_Mail_Attachments">Attachments</a> to the <a href="P_GSF_Net_Smtp_Mail_ToRecipients">ToRecipients</a>, <a href="P_GSF_Net_Smtp_Mail_CcRecipients">CcRecipients</a> and <a href="P_GSF_Net_Smtp_Mail_BccRecipients">BccRecipients</a> using the specified <a href="P_GSF_Net_Smtp_Mail_SmtpServer">SmtpServer</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Smtp_Mail_Send_1">Send(String, String, String, String, Boolean, String)</a></td><td>
Sends a Mail message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Smtp_Mail_Send_2">Send(String, String, String, String, Boolean, String, String)</a></td><td>
Sends a Mail message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Smtp_Mail_Send_3">Send(String, String, String, String, Boolean, String, String, SecureString)</a></td><td>
Sends a secure Mail message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Smtp_Mail_Send_5">Send(String, String, String, String, Boolean, String, String, String)</a></td><td>
Sends a secure Mail message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Smtp_Mail_Send_7">Send(String, String, String, String, String, String, Boolean, String)</a></td><td>
Sends a Mail message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Smtp_Mail_Send_4">Send(String, String, String, String, Boolean, String, String, SecureString, Boolean)</a></td><td>
Sends a secure Mail message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Smtp_Mail_Send_6">Send(String, String, String, String, Boolean, String, String, String, Boolean)</a></td><td>
Sends a secure Mail message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Smtp_Mail_Send_8">Send(String, String, String, String, String, String, Boolean, String, String)</a></td><td>
Sends a Mail message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#mail-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Smtp_Mail_DefaultSmtpServer">DefaultSmtpServer</a></td><td>
Default <a href="P_GSF_Net_Smtp_Mail_SmtpServer">SmtpServer</a> to be used if one is not specified.</td></tr></table>&nbsp;
<a href="#mail-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#mail-class">Back to Top</a>

## Examples
This example shows how to send an email message with attachment: 
```
using System;
using GSF.Net.Smtp;

class Program
{
    static void Main(string[] args)
    {
        Mail email = new Mail("sender@email.com", "recipient@email.com", "smtp.email.com");
        email.Subject = "Test Message";
        email.Body = "This is a test message.";
        email.IsBodyHtml = true;
        email.Attachments = @"c:\attachment.txt";
        email.Send();
        email.Dispose();

        Console.ReadLine();
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Net_Smtp">GSF.Net.Smtp Namespace</a><br />