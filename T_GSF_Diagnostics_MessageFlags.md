# MessageFlags Enumeration
 

Various flags that can be attributed to a <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum MessageFlags
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration MessageFlags
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class MessageFlags
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type MessageFlags
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.MessageFlags = function();
GSF.Diagnostics.MessageFlags.createEnum('GSF.Diagnostics.MessageFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Diagnostics.MessageFlags.None">**None**</td><td>0</td><td>No flags are specified.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageFlags.UsageIssue">**UsageIssue**</td><td>2</td><td>Indicates that a segment of code is not being used properly or ideally.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageFlags.BugReport">**BugReport**</td><td>4</td><td>Indicates that a bug in the code exists somewhere. This is helpful when the programmer suspects that certain exceptions were not properly handled.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageFlags.PerformanceIssue">**PerformanceIssue**</td><td>8</td><td>A flag indicating that a performance related issue has occurred.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageFlags.SecurityMessage">**SecurityMessage**</td><td>16</td><td>Indicates this message has security implications with it. Such as a successful/unsuccessful authentication.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageFlags.SystemHealth">**SystemHealth**</td><td>32</td><td>These messages in generally should always be logged because they report the state of the current system's health. Normally this will be when the system health is abnormal, for example, something abnormal is happening in the background that is important to note and can assist debugging other components. Messages raised here would include First Chance Exceptions and exceptions in log message routing (such as Message Suppression).</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />