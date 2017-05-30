# SchedulePart.Matches Method 
 

Determines if the <a href="P_GSF_Scheduling_SchedulePart_Values">Values</a> for the <a href="P_GSF_Scheduling_SchedulePart_DateTimePart">DateTimePart</a> that the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> object represents matches the specified *dateTime*.

**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Matches(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> dateTime
)
```

**VB**<br />
``` VB
Public Function Matches ( 
	dateTime As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Matches(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> dateTime
)
```

**F#**<br />
``` F#
member Matches : 
        dateTime : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function Matches(dateTime);
```


#### Parameters
&nbsp;<dl><dt>dateTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> against which the <a href="P_GSF_Scheduling_SchedulePart_Values">Values</a> are to be matches.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if one of the <a href="P_GSF_Scheduling_SchedulePart_Values">Values</a> matches the *dateTime*; otherwise false.

## See Also


#### Reference
<a href="T_GSF_Scheduling_SchedulePart">SchedulePart Class</a><br /><a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br />