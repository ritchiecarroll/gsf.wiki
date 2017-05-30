# ErrorElement Constructor (ElementType, Exception)
 

Creates a new instance of the <a href="T_GSF_PQDIF_Physical_ErrorElement">ErrorElement</a> class.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ErrorElement(
	<a href="T_GSF_PQDIF_Physical_ElementType">ElementType</a> typeOfElement,
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> exception
)
```

**VB**<br />
``` VB
Public Sub New ( 
	typeOfElement As <a href="T_GSF_PQDIF_Physical_ElementType">ElementType</a>,
	exception As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
public:
ErrorElement(
	<a href="T_GSF_PQDIF_Physical_ElementType">ElementType</a> typeOfElement, 
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ exception
)
```

**F#**<br />
``` F#
new : 
        typeOfElement : <a href="T_GSF_PQDIF_Physical_ElementType">ElementType</a> * 
        exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> ErrorElement
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Physical.ErrorElement = function(typeOfElement, exception);
```


#### Parameters
&nbsp;<dl><dt>typeOfElement</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_ElementType">GSF.PQDIF.Physical.ElementType</a><br />The type of the element being parsed when the error occurred.</dd><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception that occurred when parsing an element.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_ErrorElement">ErrorElement Class</a><br /><a href="Overload_GSF_PQDIF_Physical_ErrorElement__ctor">ErrorElement Overload</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />