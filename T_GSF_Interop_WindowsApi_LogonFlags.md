# WindowsApi.LogonFlags Enumeration
 

Win32 LogonFlags enumeration.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum LogonFlags
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration LogonFlags
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class LogonFlags
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type LogonFlags
```

**JavaScript**<br />
``` JavaScript
GSF.Interop.LogonFlags = function();
GSF.Interop.LogonFlags.createEnum('GSF.Interop.LogonFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.LogonFlags.WithProfile">**WithProfile**</td><td>1</td><td>Log on, then load the user's profile in the HKEY_USERS registry key. The function returns after the profile has been loaded. Loading the profile can be time-consuming, so it is best to use this value only if you must access the information in the HKEY_CURRENT_USER registry key. NOTE: Windows Server 2003: The profile is unloaded after the new process has been terminated, regardless of whether it has created child processes.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.LogonFlags.NetCredentialsOnly">**NetCredentialsOnly**</td><td>2</td><td>Log on, but use the specified credentials on the network only. The new process uses the same token as the caller, but the system creates a new logon session within LSA, and the process uses the specified credentials as the default credentials. This value can be used to create a process that uses a different set of credentials locally than it does remotely. This is useful in inter-domain scenarios where there is no trust relationship. The system does not validate the specified credentials. Therefore, the process can start, but it may not have access to network resources.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Interop">GSF.Interop Namespace</a><br />