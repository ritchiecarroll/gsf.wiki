# ActionExtensions Class
 

Defines extension methods for actions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.ActionExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class ActionExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class ActionExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class ActionExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type ActionExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ActionExtensions = function();

Type.createClass(
	'GSF.Threading.ActionExtensions');
```

The ActionExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ActionExtensions_DelayAndExecute">DelayAndExecute(Action, Int32)</a></td><td>
Execute an action on the thread pool after a specified number of milliseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ActionExtensions_DelayAndExecute_1">DelayAndExecute(Action, WaitHandle, Int32)</a></td><td>
Execute an action on the thread pool after a specified number of milliseconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ActionExtensions_TryExecute">TryExecute</a></td><td>
Attempts to execute an action and processes exceptions using the given exception handler.</td></tr></table>&nbsp;
<a href="#actionextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />