# Time.SecondsPerMonth Method 
 

Returns the number of seconds in the specified month and year.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> SecondsPerMonth(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> year,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> month
)
```

**VB**<br />
``` VB
Public Shared Function SecondsPerMonth ( 
	year As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	month As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> SecondsPerMonth(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> year, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> month
)
```

**F#**<br />
``` F#
static member SecondsPerMonth : 
        year : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        month : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.Time.SecondsPerMonth = function(year, month);
```


#### Parameters
&nbsp;<dl><dt>year</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The year.</dd><dt>month</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The month (a number ranging from 1 to 12).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of seconds, as a <a href="T_GSF_Units_Time">Time</a>, in the month for the specified year.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Month is less than 1 or greater than 12. -or- year is less than 1 or greater than 9999.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Units_Time">Time Structure</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />