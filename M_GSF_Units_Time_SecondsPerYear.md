# Time.SecondsPerYear Method 
 

Returns the number of seconds in the specified year.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> SecondsPerYear(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> year
)
```

**VB**<br />
``` VB
Public Shared Function SecondsPerYear ( 
	year As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> SecondsPerYear(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> year
)
```

**F#**<br />
``` F#
static member SecondsPerYear : 
        year : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.Time.SecondsPerYear = function(year);
```


#### Parameters
&nbsp;<dl><dt>year</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The year.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />The number of seconds in the specified year.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Year is less than 1 or greater than 9999.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Units_Time">Time Structure</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />