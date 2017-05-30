# InterprocessLock.GetNamedMutex Method (Boolean)
 

Gets a uniquely named inter-process <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> associated with the running application, typically used to detect whether an instance of the application is already running.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> GetNamedMutex(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> perUser = true
)
```

**VB**<br />
``` VB
Public Shared Function GetNamedMutex ( 
	Optional perUser As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a>^ GetNamedMutex(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> perUser = true
)
```

**F#**<br />
``` F#
static member GetNamedMutex : 
        ?perUser : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _perUser = defaultArg perUser true
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.InterprocessLock.GetNamedMutex = function(perUser);
```


#### Parameters
&nbsp;<dl><dt>perUser (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Indicates whether to generate a different name for the <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> dependent upon the user running the application.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a><br />A uniquely named inter-process <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> specific to the application; <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> is created if it does not exist.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>The named mutex exists, but the user does not have the minimum needed security access rights to use it.</td></tr></table>

## Remarks

This function uses a hash of the assembly's GUID when creating the <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a>, if it is available. If it is not available, it uses a hash of the simple name of the assembly. Although the name is hashed to help guarantee uniqueness, it is still entirely possible that another application may use that name with the same hashing algorithm to generate its <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> name. Therefore, it is best to ensure that the <a href="http://msdn2.microsoft.com/en-us/library/3zszt3c4" target="_blank">GuidAttribute</a> is defined in the AssemblyInfo of your application.

The <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> created is "Global" meaning that it will be accessible to all active application sessions including terminal service sessions. This is accomplished internally by prefixing the <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> name with "Global\". Do not use this helper function if you need to create a specifically named or non-global <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a>, such as when you need to interact with another application using a <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> that does not use this function.


## See Also


#### Reference
<a href="T_GSF_Threading_InterprocessLock">InterprocessLock Class</a><br /><a href="Overload_GSF_Threading_InterprocessLock_GetNamedMutex">GetNamedMutex Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />