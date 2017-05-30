# ErrorLogger Class
 

Represents a logger that can be used for logging handled as well as unhandled exceptions across multiple application types (Windows Application, Console Application, Windows Service, Web Application, Web Service).


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ErrorManagement_ErrorLogger">GSF.ErrorManagement.ErrorLogger</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Windows.ErrorManagement.ErrorLogger<br />
**Namespace:**&nbsp;<a href="N_GSF_Windows_ErrorManagement">GSF.Windows.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(<a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>))]
public class ErrorLogger : <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(GetType(<a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>))>
Public Class ErrorLogger
	Inherits <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(<a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>))]
public ref class ErrorLogger : public <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(<a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>))>]
type ErrorLogger =  
    class
        inherit <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Windows.ErrorManagement.ErrorLogger = function();

Type.createClass(
	'GSF.Windows.ErrorManagement.ErrorLogger',
	<a href="T_GSF_ErrorManagement_ErrorLogger">GSF.ErrorManagement.ErrorLogger</a>);
```

The ErrorLogger type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Windows_ErrorManagement_ErrorLogger__ctor">ErrorLogger</a></td><td>
Initializes a new instance of the ErrorLogger class.</td></tr></table>&nbsp;
<a href="#errorlogger-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_ActionTextMethod">ActionTextMethod</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that provides text stating the action(s) that can be taken by the end-user after an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_ApplicationName">ApplicationName</a></td><td>
Gets the name of the currently executing application.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_ApplicationType">ApplicationType</a></td><td>
Gets the type of the currently executing application.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_ContactEmail">ContactEmail</a></td><td>
Gets or sets the e-mail address where e-mail messages containing <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information are to be sent when the <a href="P_GSF_ErrorManagement_ErrorLogger_LogToEmail">LogToEmail</a> property is set to true.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_ContactName">ContactName</a></td><td>
Gets or sets the name of the person who can be contacted by the end-user in case of an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_ContactPhone">ContactPhone</a></td><td>
Gets or sets the phone number that can be used by the end-user to communicate about an encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_DatabaseLogSize">DatabaseLogSize</a></td><td>
Gets or sets the maximum exception log size to maintain when logging exceptions to the database.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object is currently enabled.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_ErrorLog">ErrorLog</a></td><td>
Get the <a href="T_GSF_IO_LogFile">LogFile</a> object used for logging <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information to a file.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_ErrorTextMethod">ErrorTextMethod</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that provides common text stating what could have possibly caused the <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_ExitOnUnhandledException">ExitOnUnhandledException</a></td><td>
Gets or sets a boolean value that indicates whether the application will terminate after logging an unhandled <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_HandleUnhandledException">HandleUnhandledException</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object must register itself to handle <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> that are not trapped inside of a try-catch block.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_LastException">LastException</a></td><td>
Get the last encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_Loggers">Loggers</a></td><td>
Gets a list of methods registered for logging information about an encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_LogToDatabase">LogToDatabase</a></td><td>
Gets or sets a boolean value that indicates whether <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information is to be written to the database.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_LogToEmail">LogToEmail</a></td><td>
Gets or sets a boolean value that indicates whether <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information is to be sent in an e-mail to the <a href="P_GSF_ErrorManagement_ErrorLogger_ContactEmail">ContactEmail</a> address.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_LogToEventLog">LogToEventLog</a></td><td>
Gets or sets a boolean value that indicates whether <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information is to be written to the <a href="http://msdn2.microsoft.com/en-us/library/34xfdz6a" target="_blank">EventLog</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_LogToFile">LogToFile</a></td><td>
Gets or sets a boolean value that indicates whether <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information is to be written to the <a href="P_GSF_ErrorManagement_ErrorLogger_ErrorLog">ErrorLog</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Windows_ErrorManagement_ErrorLogger_LogToScreenshot">LogToScreenshot</a></td><td>
Gets or sets a boolean value that indicates whether a screenshot of the user's desktop is to be taken when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is logged.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_LogToUI">LogToUI</a></td><td>
Gets or sets a boolean value that indicates whether <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information is to be displayed on the application UI.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_LogUserInfo">LogUserInfo</a></td><td>
Gets or sets a boolean value that indicates whether information about local user (for windows applications) or remote user (for web applications) is to be logged when logging an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_MoreInfoTextMethod">MoreInfoTextMethod</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that provides text containing detailed information about the encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_Name">Name</a></td><td>
Gets the unique identifier of the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the settings of <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object are to be saved to the config file.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_ScopeTextMethod">ScopeTextMethod</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that provides text stating what is going to happen as a result of the <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the settings of <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object are to be saved to the config file if the <a href="P_GSF_ErrorManagement_ErrorLogger_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_SmtpServer">SmtpServer</a></td><td>
Gets or sets the SMTP server to be used for sending e-mail messages containing <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information to the <a href="P_GSF_ErrorManagement_ErrorLogger_ContactEmail">ContactEmail</a> address.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Windows_ErrorManagement_ErrorLogger_Status">Status</a></td><td>
Gets the descriptive status of the ErrorLogger object.
 (Overrides <a href="P_GSF_ErrorManagement_ErrorLogger_Status">ErrorLogger.Status</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_SuppressInteractiveLogging">SuppressInteractiveLogging</a></td><td>
Gets or sets flag that controls if <a href="P_GSF_ErrorManagement_ErrorLogger_Loggers">Loggers</a> requiring interaction either directly or indirectly when logging handled <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> using the <a href="M_GSF_ErrorManagement_ErrorLogger_Log">Log(Exception)</a> method are enabled.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr></table>&nbsp;
<a href="#errorlogger-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_BeginInit">BeginInit</a></td><td>
Performs necessary operations before the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object properties are initialized.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_EndInit">EndInit</a></td><td>
Performs necessary operations after the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object properties are initialized.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_ExceptionToDatabase">ExceptionToDatabase</a></td><td>
Logs encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to the database.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_ExceptionToEmail">ExceptionToEmail</a></td><td>
Logs encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to an e-mail message.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_ExceptionToEventLog">ExceptionToEventLog</a></td><td>
Logs encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to the <a href="http://msdn2.microsoft.com/en-us/library/34xfdz6a" target="_blank">EventLog</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_ExceptionToFile">ExceptionToFile</a></td><td>
Logs encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to the <a href="P_GSF_ErrorManagement_ErrorLogger_ErrorLog">ErrorLog</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Windows_ErrorManagement_ErrorLogger_ExceptionToScreenshot">ExceptionToScreenshot</a></td><td>
Takes a screenshot of the user's desktop when the <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_ExceptionToUI">ExceptionToUI</a></td><td>
Logs encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to the application UI.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_ExceptionToWebPage">ExceptionToWebPage</a></td><td>
Shows <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information in a Web Site.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_ExceptionToWindowsCui">ExceptionToWindowsCui</a></td><td>
Shows <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information in a Console Application.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Windows_ErrorManagement_ErrorLogger_ExceptionToWindowsGui">ExceptionToWindowsGui</a></td><td>
Shows <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> information in a Windows Application.
 (Overrides <a href="M_GSF_ErrorManagement_ErrorLogger_ExceptionToWindowsGui">ErrorLogger.ExceptionToWindowsGui()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/az5741fh" target="_blank">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Windows_ErrorManagement_ErrorLogger_GetEmailAttachments">GetEmailAttachments</a></td><td>
Gets or sets the comma-separated or semicolon-separated list of file names to be attached to the <a href="T_GSF_Net_Smtp_Mail">Mail</a> message.
 (Overrides <a href="M_GSF_ErrorManagement_ErrorLogger_GetEmailAttachments">ErrorLogger.GetEmailAttachments()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Windows_ErrorManagement_ErrorLogger_GetExtendedMoreInfoText">GetExtendedMoreInfoText</a></td><td>
Allows other loggers to extend "more info text".
 (Overrides <a href="M_GSF_ErrorManagement_ErrorLogger_GetExtendedMoreInfoText">ErrorLogger.GetExtendedMoreInfoText(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_GetMoreInfoText">GetMoreInfoText</a></td><td>
Default <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> for <a href="P_GSF_ErrorManagement_ErrorLogger_MoreInfoTextMethod">MoreInfoTextMethod</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6szz9afc" target="_blank">GetService</a></td><td>
Returns an object that represents a service provided by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> or by its <a href="http://msdn2.microsoft.com/en-us/library/bxa2xz9d" target="_blank">Container</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_Initialize">Initialize</a></td><td>
Initializes the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Windows_ErrorManagement_ErrorLogger_LoadSettings">LoadSettings</a></td><td>
Loads saved settings for the ErrorLogger object from the config file if the <a href="P_GSF_ErrorManagement_ErrorLogger_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_ErrorManagement_ErrorLogger_LoadSettings">ErrorLogger.LoadSettings()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_Log">Log(Exception)</a></td><td>
Logs information about the encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_Log_1">Log(Exception, Boolean)</a></td><td>
Logs information about the encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ErrorManagement_ErrorLogger_OnLoggingException">OnLoggingException</a></td><td>
Raises the <a href="E_GSF_ErrorManagement_ErrorLogger_LoggingException">LoggingException</a> event.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Windows_ErrorManagement_ErrorLogger_Register">Register</a></td><td>
Registers the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object to handle unhandled <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> if the <a href="P_GSF_ErrorManagement_ErrorLogger_HandleUnhandledException">HandleUnhandledException</a> property is set to true.
 (Overrides <a href="M_GSF_ErrorManagement_ErrorLogger_Register">ErrorLogger.Register()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Windows_ErrorManagement_ErrorLogger_SaveSettings">SaveSettings</a></td><td>
Saves settings for the ErrorLogger object to the config file if the <a href="P_GSF_ErrorManagement_ErrorLogger_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_ErrorManagement_ErrorLogger_SaveSettings">ErrorLogger.SaveSettings()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Windows_ErrorManagement_ErrorLogger_Unregister">Unregister</a></td><td>
Unregister the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object from handling unhandled <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Overrides <a href="M_GSF_ErrorManagement_ErrorLogger_Unregister">ErrorLogger.Unregister()</a>.)</td></tr></table>&nbsp;
<a href="#errorlogger-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ErrorManagement_ErrorLogger_LoggingException">LoggingException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while logging an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr></table>&nbsp;
<a href="#errorlogger-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Windows_ErrorManagement_ErrorLogger_DefaultLogToScreenshot">DefaultLogToScreenshot</a></td><td>
Specifies the default value for the <a href="P_GSF_Windows_ErrorManagement_ErrorLogger_LogToScreenshot">LogToScreenshot</a> property.</td></tr></table>&nbsp;
<a href="#errorlogger-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#errorlogger-class">Back to Top</a>

## Examples
This example shows how to use the ErrorLogger component to log handled and unhandled exceptions: 
```
using System;
using System.IO;
using GSF.Windows.ErrorManagement;

class Program
{
    static ErrorLogger s_logger;

    static Program()
    {
        s_logger = new ErrorLogger();
        s_logger.LogToUI = true;                    // Show exception info on the UI.
        s_logger.LogToFile = true;                  // Log exception info to a file.
        s_logger.LogToEmail = true;                 // Send exception info in an e-mail.
        s_logger.LogToEventLog = true;              // Log exception info to the event log.
        s_logger.LogToScreenshot = true;            // Take a screenshot of desktop on exception.
        s_logger.ContactEmail = "dev@email.com";    // Provide an e-mail address.
        s_logger.HandleUnhandledException = true;   // Configure to handle unhandled exceptions.
        s_logger.PersistSettings = true;            // Save settings to the config file.
        s_logger.Initialize();                      // Initialize ErrorLogger component for use.
    }

    static void Main(string[] args)
    {
        try
        {
            // This may cause a handled FileNotFoundException if the file doesn't exist.
            string data = File.ReadAllText(@"c:\NonExistentFile.txt");
        }
        catch (Exception ex)
        {
            // When logging handled exceptions we want to disable loggers (UI logger and E-mail logger) that
            // may require interaction either directly or indirectly as it can be annoying. All the loggers
            // are enabled automatically after the handled exception has been logged.
            s_logger.SuppressInteractiveLogging();
            s_logger.Log(ex);
        }

        int numerator = 1;
        int denominator = 0;
        int result = numerator / denominator;   // This will cause an unhandled DivideByZeroException.

        Console.ReadLine();
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Windows_ErrorManagement">GSF.Windows.ErrorManagement Namespace</a><br /><a href="T_GSF_ErrorManagement_ErrorModule">GSF.ErrorManagement.ErrorModule</a><br />