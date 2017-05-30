# ConnectionStringParser.ToConnectionString Method 
 

Converts XML to a connection string.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToConnectionString(
	<a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a> element
)
```

**VB**<br />
``` VB
Public Shared Function ToConnectionString ( 
	element As <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToConnectionString(
	<a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>^ element
)
```

**F#**<br />
``` F#
static member ToConnectionString : 
        element : <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.ConnectionStringParser.ToConnectionString = function(element);
```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">System.Xml.Linq.XElement</a><br />The root element of the XML to be converted to a connection string.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A connection string converted from XML.

## See Also


#### Reference
<a href="T_GSF_Configuration_ConnectionStringParser">ConnectionStringParser Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />