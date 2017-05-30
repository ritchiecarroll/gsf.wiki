# ActionExtensions.TryExecute Method 
 

Attempts to execute an action and processes exceptions using the given exception handler.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryExecute(
	this <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> action,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function TryExecute ( 
	action As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>,
	exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryExecute(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ action, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member TryExecute : 
        action : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> * 
        exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ActionExtensions.TryExecute = function(action, exceptionHandler);
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />The action to be executed.</dd><dt>exceptionHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />The handler to be called in the event of an error.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the action was executed without errors; false otherwise.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*action* or *exceptionHandler* is null</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Threading_ActionExtensions">ActionExtensions Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />