# SecurityModule.IsAccessRestricted Method 
 

Determines if access to the requested resource is restricted by <a href="T_GSF_Security_RestrictAccessAttribute">RestrictAccessAttribute</a>.

**Namespace:**&nbsp;<a href="N_GSF_Web">GSF.Web</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsAccessRestricted()
```

**VB**<br />
``` VB
Protected Overridable Function IsAccessRestricted As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsAccessRestricted()
```

**F#**<br />
``` F#
abstract IsAccessRestricted : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override IsAccessRestricted : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function IsAccessRestricted();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if access to the requested resource is restricted, otherwise false.

## See Also


#### Reference
<a href="T_GSF_Web_SecurityModule">SecurityModule Class</a><br /><a href="N_GSF_Web">GSF.Web Namespace</a><br />