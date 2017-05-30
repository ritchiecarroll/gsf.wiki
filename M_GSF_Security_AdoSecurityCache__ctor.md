# AdoSecurityCache Constructor 
 

Creates a new instance of the <a href="T_GSF_Security_AdoSecurityCache">AdoSecurityCache</a> with the specified number of *maximumConcurrentLocks*.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public AdoSecurityCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumConcurrentLocks = 10
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional maximumConcurrentLocks As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 10
)
```

**C++**<br />
``` C++
public:
AdoSecurityCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumConcurrentLocks = 10
)
```

**F#**<br />
``` F#
new : 
        ?maximumConcurrentLocks : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _maximumConcurrentLocks = defaultArg maximumConcurrentLocks 10
*)
-> AdoSecurityCache
```

**JavaScript**<br />
``` JavaScript
GSF.Security.AdoSecurityCache = function(maximumConcurrentLocks);
```


#### Parameters
&nbsp;<dl><dt>maximumConcurrentLocks (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum concurrent reader locks to allow.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Security_AdoSecurityCache">AdoSecurityCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />