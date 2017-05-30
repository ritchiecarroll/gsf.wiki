# InitializationException Constructor (String, Exception)
 

Initializes a new instance of the <a href="T_GSF_InitializationException">InitializationException</a> class.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public InitializationException(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> message,
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> innerException
)
```

**VB**<br />
``` VB
Public Sub New ( 
	message As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	innerException As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
public:
InitializationException(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ message, 
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ innerException
)
```

**F#**<br />
``` F#
new : 
        message : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        innerException : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> InitializationException
```

**JavaScript**<br />
``` JavaScript
GSF.InitializationException = function(message, innerException);
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message that describes the error.</dd><dt>innerException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception that is the cause of the current exception.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_InitializationException">InitializationException Class</a><br /><a href="Overload_GSF_InitializationException__ctor">InitializationException Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />