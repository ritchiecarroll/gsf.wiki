# Command Class
 

Defines methods related to command line operations


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Console.Command<br />
**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Command
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class Command
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class Command abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type Command =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Console.Command = function();

Type.createClass(
	'GSF.Console.Command');
```

The Command type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Console_Command_Execute">Execute(String, String, Int32)</a></td><td>
Executes a command line operation and returns its standard output and exit code or throws an exception with the standard error.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Console_Command_Execute_2">Execute(String, String, String, String, Int32)</a></td><td>
Executes a command line operation and returns `true` if there was no standard error reported.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Console_Command_Execute_1">Execute(String, String, String, String, Boolean, Int32, Int32)</a></td><td>
Executes a command line operation and returns `true` if there was no standard error reported.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Console_Command_ShellDecode">ShellDecode</a></td><td>
Decodes a command line parameter previously encoded by <a href="M_GSF_Console_Command_ShellEncode">ShellEncode(String)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Console_Command_ShellEncode">ShellEncode</a></td><td>
Shell encodes a command line parameter by converting "\" to "\\".</td></tr></table>&nbsp;
<a href="#command-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Console">GSF.Console Namespace</a><br />