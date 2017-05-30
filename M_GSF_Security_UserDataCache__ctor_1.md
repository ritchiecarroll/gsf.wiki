# UserDataCache Constructor (Int32, Int32)
 

Creates a new instance of the <a href="T_GSF_Security_UserDataCache">UserDataCache</a> with the specified number of *maximumConcurrentLocks*.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public UserDataCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> providerID,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumConcurrentLocks
)
```

**VB**<br />
``` VB
Public Sub New ( 
	providerID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	maximumConcurrentLocks As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
UserDataCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> providerID, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumConcurrentLocks
)
```

**F#**<br />
``` F#
new : 
        providerID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        maximumConcurrentLocks : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> UserDataCache
```

**JavaScript**<br />
``` JavaScript
GSF.Security.UserDataCache = function(providerID, maximumConcurrentLocks);
```


#### Parameters
&nbsp;<dl><dt>providerID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Unique provider ID used to distinguish cached user data that may be different based on provider.</dd><dt>maximumConcurrentLocks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum concurrent reader locks to allow.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Security_UserDataCache">UserDataCache Class</a><br /><a href="Overload_GSF_Security_UserDataCache__ctor">UserDataCache Overload</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />