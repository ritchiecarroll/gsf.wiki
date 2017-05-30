# LoadingAdjustedTimestamp Class
 

This will provide the user with a timestamp based upon system loading. This timestamp will only move forward in time and may advance rapidly when trying to catch up with system time.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.LoadingAdjustedTimestamp<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class LoadingAdjustedTimestamp
```

**VB**<br />
``` VB
Public NotInheritable Class LoadingAdjustedTimestamp
```

**C++**<br />
``` C++
public ref class LoadingAdjustedTimestamp abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type LoadingAdjustedTimestamp =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.LoadingAdjustedTimestamp = function();

Type.createClass(
	'GSF.Threading.LoadingAdjustedTimestamp');
```

The LoadingAdjustedTimestamp type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Threading_LoadingAdjustedTimestamp_CurrentTime">CurrentTime</a></td><td>
Gets the current loading Adjusted Time</td></tr></table>&nbsp;
<a href="#loadingadjustedtimestamp-class">Back to Top</a>

## Remarks
The purpose for this class is to allow LagTime values to dynamically adjust based on perceived system performance. There were issues where the system would have multi second delays introduced based on exception handling or long garbage collection cycles that would cause all measurements to arrive outside the typical system lag time. This class attempts to detect when these events occur and provide increased lag time during these windows.

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />