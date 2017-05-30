# ConnectionStringParser.ToXML Method 
 

Converts a connection string to XML.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a> ToXML(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> connectionString
)
```

**VB**<br />
``` VB
Public Shared Function ToXML ( 
	connectionString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>^ ToXML(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ connectionString
)
```

**F#**<br />
``` F#
static member ToXML : 
        connectionString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.ConnectionStringParser.ToXML = function(connectionString);
```


#### Parameters
&nbsp;<dl><dt>connectionString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The connection string to be converted to XML.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a><br />The XML root element converted from the connection string.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The connection string does not define exactly one root element.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Configuration_ConnectionStringParser">ConnectionStringParser Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />