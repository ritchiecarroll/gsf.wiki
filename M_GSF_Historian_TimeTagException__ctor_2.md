# TimeTagException Constructor (String, Exception)
 

Initializes a new instance of the <a href="T_GSF_Historian_TimeTagException">TimeTagException</a> class with a specified error *message* and a reference to the *innerException* that is the cause of this exception.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TimeTagException(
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
TimeTagException(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ message, 
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ innerException
)
```

**F#**<br />
``` F#
new : 
        message : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        innerException : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> TimeTagException
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.TimeTagException = function(message, innerException);
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message that explains the reason for the exception.</dd><dt>innerException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception that is the cause of the current exception, or a `null` reference if no inner exception is specified.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_TimeTagException">TimeTagException Class</a><br /><a href="Overload_GSF_Historian_TimeTagException__ctor">TimeTagException Overload</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />