# TimeSpanExtensions.ToElapsedTimeString Method 
 

Converts the <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> value into a textual representation of years, days, hours, minutes and seconds with the specified number of fractional digits.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToElapsedTimeString(
	this <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> secondPrecision = 2,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> minimumSubSecondResolution = 0.001
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ToElapsedTimeString ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>,
	Optional secondPrecision As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 2,
	Optional minimumSubSecondResolution As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 0.001
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToElapsedTimeString(
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> value, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> secondPrecision = 2, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> minimumSubSecondResolution = 0.001
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ToElapsedTimeString : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> * 
        ?secondPrecision : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?minimumSubSecondResolution : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
(* Defaults:
        let _secondPrecision = defaultArg secondPrecision 2
        let _minimumSubSecondResolution = defaultArg minimumSubSecondResolution 0.001
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSpanExtensions.ToElapsedTimeString = function(value, secondPrecision, minimumSubSecondResolution);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> to process.</dd><dt>secondPrecision (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of fractional digits to display for seconds. Defaults to 2.</dd><dt>minimumSubSecondResolution (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Minimum sub-second resolution to display. Defaults to <a href="F_GSF_Units_SI_Milli">Milli</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of the value of this <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>, consisting of the number of years, days, hours, minutes and seconds represented by this value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*minimumSubSecondResolution* is not less than or equal to <a href="F_GSF_Units_SI_Milli">Milli</a> or *minimumSubSecondResolution* is not defined in <a href="P_GSF_Units_SI_Factors">Factors</a> array.</td></tr></table>

## Remarks
Set second precision to -1 to suppress seconds display.

## Examples
DateTime g_start = DateTime.UtcNow; DateTime EndTime = DateTime.UtcNow; TimeSpan duration = EndTime.Subtract(g_start); Console.WriteLine("Elapsed Time = " + duration.ToElapsedTimeString());

## See Also


#### Reference
<a href="T_GSF_TimeSpanExtensions">TimeSpanExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />