# Logger Class
 

Manages the collection and reporting of logging information in a system.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Diagnostics.Logger<br />
**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Logger
```

**VB**<br />
``` VB
Public NotInheritable Class Logger
```

**C++**<br />
``` C++
public ref class Logger abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Logger =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.Logger = function();

Type.createClass(
	'GSF.Diagnostics.Logger');
```

The Logger type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Diagnostics_Logger_ShouldSuppressFirstChanceLogMessages">ShouldSuppressFirstChanceLogMessages</a></td><td>
Gets if First Chance Exception Log Messages should be suppressed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Diagnostics_Logger_ShouldSuppressLogMessages">ShouldSuppressLogMessages</a></td><td>
Gets if Log Messages should be suppressed.</td></tr></table>&nbsp;
<a href="#logger-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Diagnostics_Logger_AppendStackMessages">AppendStackMessages(LogStackMessages)</a></td><td>
Temporarily appends data to the thread's stack so the data can be propagated to any messages generated on this thread. Be sure to call Dispose on the returned object to remove this from the stack.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Diagnostics_Logger_AppendStackMessages_1">AppendStackMessages(String, String)</a></td><td>
Temporarily appends data to the thread's stack so the data can be propagated to any messages generated on this thread. Be sure to call Dispose on the returned object to remove this from the stack.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Diagnostics_Logger_CreatePublisher">CreatePublisher</a></td><td>
Looks up the type of the log source</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Diagnostics_Logger_CreateSubscriber">CreateSubscriber</a></td><td>
Creates a <a href="T_GSF_Diagnostics_LogSubscriber">LogSubscriber</a></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Diagnostics_Logger_GetStackMessages">GetStackMessages</a></td><td>
Searches the current stack frame for all related messages that will be published with this message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Diagnostics_Logger_OverrideSuppressLogMessages">OverrideSuppressLogMessages</a></td><td>
Sets a flag that will allow log messages to be raised again. Remember to dispose of the callback to remove this override.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Diagnostics_Logger_SuppressFirstChanceExceptionLogMessages">SuppressFirstChanceExceptionLogMessages</a></td><td>
Sets a flag that will prevent First Chance Exception log messages from being raised on this thread. Remember to dispose of the callback to remove this suppression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Diagnostics_Logger_SuppressLogMessages">SuppressLogMessages</a></td><td>
Sets a flag that will prevent log messages from being raised on this thread. Remember to dispose of the callback to remove this suppression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Diagnostics_Logger_SwallowException">SwallowException</a></td><td>
Logs that a first chance exception was intentionally not handled for the provided reason. In the LogFileViewer it will filter messages differently if it was indicated that they were swallowed.</td></tr></table>&nbsp;
<a href="#logger-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Diagnostics_Logger_Console">Console</a></td><td>
The default console based log subscriber.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Diagnostics_Logger_FileWriter">FileWriter</a></td><td>
The default file based log writer.</td></tr></table>&nbsp;
<a href="#logger-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />