# TemplatedExpressionParser.Execute Method 
 

Executes replacements using provided *substitutions* dictionary on the currently defined <a href="P_GSF_Parsing_TemplatedExpressionParser_TemplatedExpression">TemplatedExpression</a> value and optionally evaluates any expressions.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> Execute(
	<a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> substitutions,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreCase = true,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> evaluateExpressions = true
)
```

**VB**<br />
``` VB
Public Function Execute ( 
	substitutions As <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>),
	Optional ignoreCase As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional evaluateExpressions As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ Execute(
	<a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ substitutions, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreCase = true, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> evaluateExpressions = true
)
```

**F#**<br />
``` F#
member Execute : 
        substitutions : <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> * 
        ?ignoreCase : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?evaluateExpressions : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _ignoreCase = defaultArg ignoreCase true
        let _evaluateExpressions = defaultArg evaluateExpressions true
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function Execute(substitutions, ignoreCase, evaluateExpressions);
```


#### Parameters
&nbsp;<dl><dt>substitutions</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">System.Collections.Generic.IDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Dictionary of substitutions. Dictionary keys are tokens to be replaced by the values.</dd><dt>ignoreCase (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if substitutions should be case insensitive. Defaults to `true`.</dd><dt>evaluateExpressions (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if expressions should be evaluated. Defaults to `true`.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string that was based on <a href="P_GSF_Parsing_TemplatedExpressionParser_TemplatedExpression">TemplatedExpression</a> with tokens replaced and expressions evaluated.

## Remarks

The default token start and end delimiters are { and } but can be overridden in <a href="T_GSF_Parsing_TemplatedExpressionParser">TemplatedExpressionParser</a> constructor. All substitution tokens surrounded by <a href="P_GSF_Parsing_TemplatedExpressionParser_StartTokenDelimiter">StartTokenDelimiter</a> and <a href="P_GSF_Parsing_TemplatedExpressionParser_EndTokenDelimiter">EndTokenDelimiter</a> (e.g., {token}) will be immediately replaced with their string equivalents before further expression evaluation. As a result of the expression syntax <, >, =, and ! are reserved expressions symbols; <a href="P_GSF_Parsing_TemplatedExpressionParser_StartTokenDelimiter">StartTokenDelimiter</a>, <a href="P_GSF_Parsing_TemplatedExpressionParser_EndTokenDelimiter">EndTokenDelimiter</a>, <a href="P_GSF_Parsing_TemplatedExpressionParser_StartExpressionDelimiter">StartExpressionDelimiter</a> and <a href="P_GSF_Parsing_TemplatedExpressionParser_EndExpressionDelimiter">EndExpressionDelimiter</a> are reserved delimiter symbols. To embed any reserved symbol into the <a href="P_GSF_Parsing_TemplatedExpressionParser_TemplatedExpression">TemplatedExpression</a> so that it appears in the evaluated result, escape the symbol by prefixing it with a backslash, e.g., \{.

The default expression start and end delimiters are [ and ] but can be overridden in <a href="T_GSF_Parsing_TemplatedExpressionParser">TemplatedExpressionParser</a> constructor. Expressions are represented in the form of [?expression[result]] and can be nested, e.g. ([?expression1[?expression2[result]]]). Expressions should not contain extraneous white space for proper evaluation. Only simple boolean comparison operations are allowed in expressions, e.g., A=B (or A==B), A!=B (or A<>B), A>B, A>=B, A<B and A<=B - nothing more. Any expression that fails to evaluate will be evaluated as FALSE. Note that if both left (A) and right (B) operands can be parsed as a numeric value then the expression will be numerically evaluated otherwise expression will be a culture-invariant string comparison. Nested expressions are evaluated as cumulative AND operators. There is no defined nesting limit.

Advanced expressions can be parsed using the eval function, e.g., eval{1 + 2}. Eval function expression is delimited by the currently defined token delimiters, { and } by default. The evaluation engine deals with numbers and strings. The typing of numeric literals follow C# standards, suffixes such as d, f and m may be used to explicitly specify the numeric type. If no numeric suffix is provided, the default type of a numeric literal is assumed to be <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>. String literals should be specified using single quotes instead of double quotes, this includes substitution parameters, e.g., `eval{'{DeviceAcronym}'.Length + 1}`. Advanced evaluation expressions using the eval function are always parsed after common expressions. Eval functions cannot be nested.


## See Also


#### Reference
<a href="T_GSF_Parsing_TemplatedExpressionParser">TemplatedExpressionParser Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />