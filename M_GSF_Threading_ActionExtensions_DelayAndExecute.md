# ActionExtensions.DelayAndExecute Method (Action, Int32)
 

Execute an action on the thread pool after a specified number of milliseconds.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a> DelayAndExecute(
	this <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> action,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> delay
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function DelayAndExecute ( 
	action As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>,
	delay As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a>^ DelayAndExecute(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ action, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> delay
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member DelayAndExecute : 
        action : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> * 
        delay : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ActionExtensions.DelayAndExecute = function(action, delay);
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />The action to be executed.</dd><dt>delay</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The amount of time to wait before execution, in milliseconds.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a><br />A cancellation token that can be used to cancel the operation.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Threading_ActionExtensions">ActionExtensions Class</a><br /><a href="Overload_GSF_Threading_ActionExtensions_DelayAndExecute">DelayAndExecute Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />