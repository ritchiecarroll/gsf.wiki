# NumericalAnalysisExtensions.StandardDeviation Method (IEnumerable(Decimal), Boolean)
 

Computes the standard deviation over a sequence of <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a> values.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> StandardDeviation(
	this <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a>> source,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> calculateForSample = false
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function StandardDeviation ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>),
	Optional calculateForSample As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
) As <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a> StandardDeviation(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> calculateForSample = false
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member StandardDeviation : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a>> * 
        ?calculateForSample : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _calculateForSample = defaultArg calculateForSample false
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.NumericalAnalysis.NumericalAnalysisExtensions.StandardDeviation = function(source, calculateForSample);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>)<br />Source data sample.</dd><dt>calculateForSample (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to `true` to calculate for estimated population size, or `false` for full population.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a><br />The standard deviation of the sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*source* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*source* does not contain enough values to produce a result.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_NumericalAnalysisExtensions">NumericalAnalysisExtensions Class</a><br /><a href="Overload_GSF_NumericalAnalysis_NumericalAnalysisExtensions_StandardDeviation">StandardDeviation Overload</a><br /><a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis Namespace</a><br />