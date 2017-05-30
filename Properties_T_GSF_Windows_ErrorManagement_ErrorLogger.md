# ErrorLogger Properties
 

The <a href="T_GSF_Windows_ErrorManagement_ErrorLogger">ErrorLogger</a> type exposes the following members.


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
Gets the descriptive status of the <a href="T_GSF_Windows_ErrorManagement_ErrorLogger">ErrorLogger</a> object.
 (Overrides <a href="P_GSF_ErrorManagement_ErrorLogger_Status">ErrorLogger.Status</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ErrorManagement_ErrorLogger_SuppressInteractiveLogging">SuppressInteractiveLogging</a></td><td>
Gets or sets flag that controls if <a href="P_GSF_ErrorManagement_ErrorLogger_Loggers">Loggers</a> requiring interaction either directly or indirectly when logging handled <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> using the <a href="M_GSF_ErrorManagement_ErrorLogger_Log">Log(Exception)</a> method are enabled.
 (Inherited from <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>.)</td></tr></table>&nbsp;
<a href="#errorlogger-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Windows_ErrorManagement_ErrorLogger">ErrorLogger Class</a><br /><a href="N_GSF_Windows_ErrorManagement">GSF.Windows.ErrorManagement Namespace</a><br />