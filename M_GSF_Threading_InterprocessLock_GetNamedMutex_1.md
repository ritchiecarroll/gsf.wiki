# InterprocessLock.GetNamedMutex Method (String)
 

Gets a uniquely named inter-process <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> associated with the specified *name* that identifies a source object needing concurrency locking.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> GetNamedMutex(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name
)
```

**VB**<br />
``` VB
Public Shared Function GetNamedMutex ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a>^ GetNamedMutex(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name
)
```

**F#**<br />
``` F#
static member GetNamedMutex : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.InterprocessLock.GetNamedMutex = function(name);
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Identifying name of source object needing concurrency locking (e.g., a path and file name).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a><br />A uniquely named inter-process <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> specific to *name*; <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> is created if it does not exist.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Argument *name* cannot be empty, null or white space.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>The named mutex exists, but the user does not have the minimum needed security access rights to use it.</td></tr></table>

## Remarks

This function uses a hash of the *name* when creating the <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a>, not the actual *name* - this way restrictions on the *name* length do not need to be a user concern. All processes needing an inter-process <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> need to use this same function to ensure access to the same <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a>.

The *name* can be a string of any length (must not be empty, null or white space) and is not case-sensitive. All hashes of the *name* used to create the global <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> are first converted to lower case.

The <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> created is "Global" meaning that it will be accessible to all active application sessions including terminal service sessions. This is accomplished internally by prefixing the <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> name with "Global\"; it is not necessary for the user to be concerned with the length or contents of the *name* in this method as long as the same *name* is used for each application. Do not use this helper function if you need to create a specifically named or non-global <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a>, such as when you need to interact with another application using a <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> that does not use this function.


## See Also


#### Reference
<a href="T_GSF_Threading_InterprocessLock">InterprocessLock Class</a><br /><a href="Overload_GSF_Threading_InterprocessLock_GetNamedMutex">GetNamedMutex Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />