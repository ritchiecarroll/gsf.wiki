# ActionExtensions.DelayAndExecute Method (Action, WaitHandle, Int32)
 

Execute an action on the thread pool after a specified number of milliseconds.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void DelayAndExecute(
	this <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> action,
	<a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> waitObj,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> delay
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub DelayAndExecute ( 
	action As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>,
	waitObj As <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>,
	delay As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void DelayAndExecute(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ action, 
	<a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>^ waitObj, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> delay
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member DelayAndExecute : 
        action : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> * 
        waitObj : <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> * 
        delay : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ActionExtensions.DelayAndExecute = function(action, waitObj, delay);
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />The action to be executed.</dd><dt>waitObj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">System.Threading.WaitHandle</a><br />The wait handle to be used to cancel execution.</dd><dt>delay</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The amount of time to wait before execution, in milliseconds.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Threading_ActionExtensions">ActionExtensions Class</a><br /><a href="Overload_GSF_Threading_ActionExtensions_DelayAndExecute">DelayAndExecute Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />