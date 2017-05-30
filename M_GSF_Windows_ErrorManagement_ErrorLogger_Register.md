# ErrorLogger.Register Method 
 

Registers the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object to handle unhandled <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> if the <a href="P_GSF_ErrorManagement_ErrorLogger_HandleUnhandledException">HandleUnhandledException</a> property is set to true.

**Namespace:**&nbsp;<a href="N_GSF_Windows_ErrorManagement">GSF.Windows.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Register()
```

**VB**<br />
``` VB
Protected Overrides Function Register As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Register() override
```

**F#**<br />
``` F#
abstract Register : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Register : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Register();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if handlers were registered; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_Windows_ErrorManagement_ErrorLogger">ErrorLogger Class</a><br /><a href="N_GSF_Windows_ErrorManagement">GSF.Windows.ErrorManagement Namespace</a><br />