# RestrictAccessAttribute.CheckAccess Method 
 

Checks if the current thread principal has at least one of the <a href="P_GSF_Security_RestrictAccessAttribute_Roles">Roles</a> in order to have access.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CheckAccess()
```

**VB**<br />
``` VB
Public Function CheckAccess As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CheckAccess()
```

**F#**<br />
``` F#
member CheckAccess : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function CheckAccess();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the current thread principal has access, otherwise false.

## See Also


#### Reference
<a href="T_GSF_Security_RestrictAccessAttribute">RestrictAccessAttribute Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />