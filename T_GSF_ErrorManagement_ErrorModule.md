# ErrorModule Class
 

Represents an HTTP module that can be used to handle exceptions globally in Web Sites and Web Services.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ErrorManagement.ErrorModule<br />
**Namespace:**&nbsp;<a href="N_GSF_ErrorManagement">GSF.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ErrorModule : <a href="http://msdn2.microsoft.com/en-us/library/wc2zw2d4" target="_blank">IHttpModule</a>
```

**VB**<br />
``` VB
Public Class ErrorModule
	Implements <a href="http://msdn2.microsoft.com/en-us/library/wc2zw2d4" target="_blank">IHttpModule</a>
```

**C++**<br />
``` C++
public ref class ErrorModule : <a href="http://msdn2.microsoft.com/en-us/library/wc2zw2d4" target="_blank">IHttpModule</a>
```

**F#**<br />
``` F#
type ErrorModule =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/wc2zw2d4" target="_blank">IHttpModule</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ErrorManagement.ErrorModule = function();

Type.createClass(
	'GSF.ErrorManagement.ErrorModule',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/wc2zw2d4" target="_blank">IHttpModule</a>);
```

The ErrorModule type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_ErrorModule__ctor">ErrorModule</a></td><td>
Initializes a new instance of the ErrorModule class</td></tr></table>&nbsp;
<a href="#errormodule-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_GSF_ErrorManagement_ErrorModule_Logger">Logger</a></td><td>
Gets the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object used by the ErrorModule object for logging exceptions.</td></tr></table>&nbsp;
<a href="#errormodule-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_ErrorModule_Dispose">Dispose</a></td><td>
Disposes the resources (other than memory) used by the ErrorModule.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ErrorManagement_ErrorModule_Init">Init</a></td><td>
Initializes the ErrorModule and prepares it to handle requests.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#errormodule-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#errormodule-class">Back to Top</a>

## Examples
Below is the config file entry required for enabling error handling using ErrorModule: 
```
<configuration>
  <system.web>
    <httpModules>
      <add name="ErrorModule" type="GSF.ErrorManagement.ErrorModule, GSF.Core" />
    </httpModules>
  </system.web>
</configuration>
```
 Below is the config file entry required for changing the settings of <a href="P_GSF_ErrorManagement_ErrorModule_Logger">Logger</a>: 
```
<configuration>
  <configSections>
    <section name="categorizedSettings" type="GSF.Configuration.CategorizedSettingsSection, GSF.Core" />
  </configSections>
  <categorizedSettings>
    <errorLogger>
      <add name="LogToUI" value="False" description="True if an encountered exception is to be logged to the User Interface; otherwise False."
        encrypted="false" />
      <add name="LogToFile" value="True" description="True if an encountered exception is to be logged to a file; otherwise False."
        encrypted="false" />
      <add name="LogToEmail" value="False" description="True if an email is to be sent to ContactEmail with the details of an encountered exception; otherwise False."
        encrypted="false" />
      <add name="LogToEventLog" value="True" description="True if an encountered exception is to be logged to the Event Log; otherwise False."
        encrypted="false" />
      <add name="LogToScreenshot" value="False" description="True if a screenshot is to be taken when an exception is encountered; otherwise False."
        encrypted="false" />
      <add name="SmtpServer" value="smtp.email.com" description="Name of the SMTP server to be used for sending the email messages."
        encrypted="false" />
      <add name="ContactEmail" value="" description="Comma-seperated list of recipient email addresses for the email message."
        encrypted="false" />
      <add name="ContactName" value="" description="Name of the person that the end-user can contact when an exception is encountered."
        encrypted="false" />
      <add name="ContactPhone" value="" description="Phone number of the person that the end-user can contact when an exception is encountered."
        encrypted="false" />
      <add name="HandleUnhandledException" value="True" description="True if unhandled exceptions are to be handled automatically; otherwise False."
        encrypted="false" />
      <add name="ExitOnUnhandledException" value="False" description="True if the application must exit when an unhandled exception is encountered; otherwise False."
        encrypted="false" />
    </errorLogger>
  </categorizedSettings>
</configuration>
```


## See Also


#### Reference
<a href="N_GSF_ErrorManagement">GSF.ErrorManagement Namespace</a><br /><a href="T_GSF_ErrorManagement_ErrorLogger">GSF.ErrorManagement.ErrorLogger</a><br />