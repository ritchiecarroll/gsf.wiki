# InterprocessLock.GetNamedSemaphore Method (Boolean, Int32, Int32)
 

Gets a uniquely named inter-process <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> associated with the running application, typically used to detect whether some number of instances of the application are already running.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> GetNamedSemaphore(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> perUser = true,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumCount = 10,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> initialCount = -1
)
```

**VB**<br />
``` VB
Public Shared Function GetNamedSemaphore ( 
	Optional perUser As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional maximumCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 10,
	Optional initialCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = -1
) As <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a>^ GetNamedSemaphore(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> perUser = true, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumCount = 10, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> initialCount = -1
)
```

**F#**<br />
``` F#
static member GetNamedSemaphore : 
        ?perUser : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?maximumCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?initialCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _perUser = defaultArg perUser true
        let _maximumCount = defaultArg maximumCount 10
        let _initialCount = defaultArg initialCount -1
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.InterprocessLock.GetNamedSemaphore = function(perUser, maximumCount, initialCount);
```


#### Parameters
&nbsp;<dl><dt>perUser (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Indicates whether to generate a different name for the <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> dependent upon the user running the application.</dd><dt>maximumCount (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum number of requests for the semaphore that can be granted concurrently.</dd><dt>initialCount (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The initial number of requests for the semaphore that can be granted concurrently, or -1 to default to *maximumCount*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a><br />A uniquely named inter-process <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> specific to entry assembly; <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> is created if it does not exist.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>The named semaphore exists, but the user does not have the minimum needed security access rights to use it.</td></tr></table>

## Remarks

This function uses a hash of the assembly's GUID when creating the <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a>, if it is available. If it is not available, it uses a hash of the simple name of the assembly. Although the name is hashed to help guarantee uniqueness, it is still entirely possible that another application may use that name with the same hashing algorithm to generate its <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> name. Therefore, it is best to ensure that the <a href="http://msdn2.microsoft.com/en-us/library/3zszt3c4" target="_blank">GuidAttribute</a> is defined in the AssemblyInfo of your application.

The <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> created is "Global" meaning that it will be accessible to all active application sessions including terminal service sessions. This is accomplished internally by prefixing the <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> name with "Global\". Do not use this helper function if you need to create a specifically named or non-global <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a>, such as when you need to interact with another application using a <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> that does not use this function.


## See Also


#### Reference
<a href="T_GSF_Threading_InterprocessLock">InterprocessLock Class</a><br /><a href="Overload_GSF_Threading_InterprocessLock_GetNamedSemaphore">GetNamedSemaphore Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />