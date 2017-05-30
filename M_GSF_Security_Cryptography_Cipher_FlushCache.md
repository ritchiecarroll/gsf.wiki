# Cipher.FlushCache Method 
 

Blocks current thread and waits for any pending save of local system key cache to complete.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void FlushCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> millisecondsTimeout = -1
)
```

**VB**<br />
``` VB
Public Shared Sub FlushCache ( 
	Optional millisecondsTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = -1
)
```

**C++**<br />
``` C++
public:
static void FlushCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> millisecondsTimeout = -1
)
```

**F#**<br />
``` F#
static member FlushCache : 
        ?millisecondsTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _millisecondsTimeout = defaultArg millisecondsTimeout -1
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Cipher.FlushCache = function(millisecondsTimeout);
```


#### Parameters
&nbsp;<dl><dt>millisecondsTimeout (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of milliseconds to wait, or <a href="http://msdn2.microsoft.com/en-us/library/65fh19xy" target="_blank">Infinite</a>(-1) to wait indefinitely.</dd></dl>

## Remarks

This method only needs to be used if crypto cache changes could be pending during application shutdown (i.e., executing ciphers with new keys that have not been saved, using existing keys does not queue crypto cache updates) to ensure keys are flushed before exit.

For most applications it is expected that this method would be rarely needed. However, possible usage scenarios would include:<br />
&nbsp;<ul><li>Writing an application that establishes crypto keys where application lifetime would be very short (i.e., run, create keys, exit).</li><li>Creating new crypto keys during application shutdown (i.e., performing ciphers with non-existing keys at shutdown).</li></ul>

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Cipher">Cipher Class</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />