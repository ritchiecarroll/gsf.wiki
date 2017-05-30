# Arguments Constructor (SerializationInfo, StreamingContext)
 

Creates a new <a href="T_GSF_Console_Arguments">Arguments</a> from serialization parameters.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected Arguments(
	<a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> info,
	<a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> context
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	info As <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a>,
	context As <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a>
)
```

**C++**<br />
``` C++
protected:
Arguments(
	<a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a>^ info, 
	<a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> context
)
```

**F#**<br />
``` F#
new : 
        info : <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> * 
        context : <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> -> Arguments
```

**JavaScript**<br />
``` JavaScript
GSF.Console.Arguments = function(info, context);
```


#### Parameters
&nbsp;<dl><dt>info</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">System.Runtime.Serialization.SerializationInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with populated with data.</dd><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">System.Runtime.Serialization.StreamingContext</a><br />The source <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> for this deserialization.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Console_Arguments">Arguments Class</a><br /><a href="Overload_GSF_Console_Arguments__ctor">Arguments Overload</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />