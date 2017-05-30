# ThreadPoolTrace Class
 

Executes a trace on the <a href="http://msdn2.microsoft.com/en-us/library/y5htx827" target="_blank">ThreadPool</a> for all callbacks currently queued. This will not include work items that have a time delayed callback.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Diagnostics.ThreadPoolTrace<br />
**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class ThreadPoolTrace
```

**VB**<br />
``` VB
Public NotInheritable Class ThreadPoolTrace
```

**C++**<br />
``` C++
public ref class ThreadPoolTrace abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type ThreadPoolTrace =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.ThreadPoolTrace = function();

Type.createClass(
	'GSF.Diagnostics.ThreadPoolTrace');
```

The ThreadPoolTrace type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Diagnostics_ThreadPoolTrace_WorksInThisRuntime">WorksInThisRuntime</a></td><td>
Indicates that this trace works in the runtime version of .NET.</td></tr></table>&nbsp;
<a href="#threadpooltrace-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Diagnostics_ThreadPoolTrace_GetTrace">GetTrace</a></td><td>
Traces all queued items on the ThreadPool.</td></tr></table>&nbsp;
<a href="#threadpooltrace-class">Back to Top</a>

## Remarks
This class heavily relies on reflection to get the ThreadPool queue. Therefore it is very unlikely to work in MONO and can break if Microsoft changes any of the member names or how the ThreadPool works. In this case <a href="P_GSF_Diagnostics_ThreadPoolTrace_WorksInThisRuntime">WorksInThisRuntime</a> will be set to false and <a href="M_GSF_Diagnostics_ThreadPoolTrace_GetTrace">GetTrace(StringBuilder)</a> will return "Not Supported"

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />