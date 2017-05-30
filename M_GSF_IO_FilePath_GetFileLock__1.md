# FilePath.GetFileLock(*T*) Method 
 

Gets a lock on the file using the given lock function.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T GetFileLock<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fileName,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, T> lockFunction,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> secondsToWait = 5,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> retryMilliseconds = 200
)

```

**VB**<br />
``` VB
Public Shared Function GetFileLock(Of T) ( 
	fileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	lockFunction As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, T),
	Optional secondsToWait As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 5,
	Optional retryMilliseconds As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 200
) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
static T GetFileLock(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fileName, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, T>^ lockFunction, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> secondsToWait = 5, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> retryMilliseconds = 200
)
```

**F#**<br />
``` F#
static member GetFileLock : 
        fileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        lockFunction : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, 'T> * 
        ?secondsToWait : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?retryMilliseconds : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _secondsToWait = defaultArg secondsToWait 5
        let _retryMilliseconds = defaultArg retryMilliseconds 200
*)
-> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the on which the lock is to be obtained.</dd><dt>lockFunction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, *T*)<br />The function to be called in order to get the file lock.</dd><dt>secondsToWait (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The number of seconds to wait before giving up on the file lock.</dd><dt>retryMilliseconds (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of milliseconds to wait between attempts to obtain the file lock.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The return value of the lock function.</dd></dl>

#### Return Value
Type: *T*<br />The return value of the lock function.

## Remarks

The intent of this function is to provide a sane method for opening a file which may produce errors due to read/write contention. Usage of this class is fairly simple using the static methods built into the <a href="http://msdn2.microsoft.com/en-us/library/3saad2h5" target="_blank">File</a> class.

```
using (StreamReader reader = GetFileLock(File.OpenText))
{
    // Read lines from the file
}
```

```
using (FileStream stream = GetFileLock(File.Create))
{
    // Write bytes into the file
}
```

This method will only retry if an <a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a> occurs while executing the *lockFunction*. After retrying for at least *secondsToWait* seconds, this function will throw the last IOException it encountered.


## See Also


#### Reference
<a href="T_GSF_IO_FilePath">FilePath Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />