# SerialClient.ValidateConnectionString Method 
 

Validates the specified *connectionString*.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void ValidateConnectionString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> connectionString
)
```

**VB**<br />
``` VB
Protected Overrides Sub ValidateConnectionString ( 
	connectionString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
virtual void ValidateConnectionString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ connectionString
) override
```

**F#**<br />
``` F#
abstract ValidateConnectionString : 
        connectionString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
override ValidateConnectionString : 
        connectionString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ValidateConnectionString(connectionString);
```


#### Parameters
&nbsp;<dl><dt>connectionString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Connection string to be validated.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Port property is missing.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>BaudRate property is missing.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Parity property is missing.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>StopBits property is missing.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>DataBits property is missing.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Communication_SerialClient">SerialClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />