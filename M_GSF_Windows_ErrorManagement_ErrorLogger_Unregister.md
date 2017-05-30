# ErrorLogger.Unregister Method 
 

Unregister the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object from handling unhandled <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.

**Namespace:**&nbsp;<a href="N_GSF_Windows_ErrorManagement">GSF.Windows.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Unregister()
```

**VB**<br />
``` VB
Protected Overrides Function Unregister As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Unregister() override
```

**F#**<br />
``` F#
abstract Unregister : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Unregister : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Unregister();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if handlers were unregistered; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_Windows_ErrorManagement_ErrorLogger">ErrorLogger Class</a><br /><a href="N_GSF_Windows_ErrorManagement">GSF.Windows.ErrorManagement Namespace</a><br />