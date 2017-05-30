# Common.IIf(*T*) Method 
 

Returns one of two strongly-typed objects.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T IIf<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> expression,
	T truePart,
	T falsePart
)

```

**VB**<br />
``` VB
Public Shared Function IIf(Of T) ( 
	expression As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	truePart As T,
	falsePart As T
) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
static T IIf(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> expression, 
	T truePart, 
	T falsePart
)
```

**F#**<br />
``` F#
static member IIf : 
        expression : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        truePart : 'T * 
        falsePart : 'T -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />The expression you want to evaluate.</dd><dt>truePart</dt><dd>Type: *T*<br />Returned if expression evaluates to True.</dd><dt>falsePart</dt><dd>Type: *T*<br />Returned if expression evaluates to False.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Return type used for immediate expression</dd></dl>

#### Return Value
Type: *T*<br />One of two objects, depending on the evaluation of given expression.

## Remarks

This function acts as a strongly-typed immediate if (a.k.a. inline if).

It is expected that this function will only be used in languages that do not support ?: conditional operations, e.g., Visual Basic.NET. In Visual Basic this function can be used as a strongly-typed IIf replacement by specifying "Imports GSF.Common".


## See Also


#### Reference
<a href="T_GSF_Common">Common Class</a><br /><a href="N_GSF">GSF Namespace</a><br />