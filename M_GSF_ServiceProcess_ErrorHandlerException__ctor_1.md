# ErrorHandlerException Constructor (SerializationInfo, StreamingContext)
 

Initializes a new instance of the <a href="T_GSF_ServiceProcess_ErrorHandlerException">ErrorHandlerException</a> class with serialized data.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected ErrorHandlerException(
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
ErrorHandlerException(
	<a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a>^ info, 
	<a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> context
)
```

**F#**<br />
``` F#
new : 
        info : <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> * 
        context : <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> -> ErrorHandlerException
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceProcess.ErrorHandlerException = function(info, context);
```


#### Parameters
&nbsp;<dl><dt>info</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">System.Runtime.Serialization.SerializationInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> that holds the serialized object data about the exception being thrown.</dd><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">System.Runtime.Serialization.StreamingContext</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> that contains contextual information about the source or destination.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The *info* parameter is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_blank">SerializationException</a></td><td>The class name is null or <a href="http://msdn2.microsoft.com/en-us/library/sh5cw61c" target="_blank">HResult</a> is zero (0).</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ErrorHandlerException">ErrorHandlerException Class</a><br /><a href="Overload_GSF_ServiceProcess_ErrorHandlerException__ctor">ErrorHandlerException Overload</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />