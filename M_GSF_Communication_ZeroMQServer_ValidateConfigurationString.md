# ZeroMQServer.ValidateConfigurationString Method 
 

Validates the specified *configurationString*.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void ValidateConfigurationString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configurationString
)
```

**VB**<br />
``` VB
Protected Overrides Sub ValidateConfigurationString ( 
	configurationString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
virtual void ValidateConfigurationString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configurationString
) override
```

**F#**<br />
``` F#
abstract ValidateConfigurationString : 
        configurationString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
override ValidateConfigurationString : 
        configurationString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ValidateConfigurationString(configurationString);
```


#### Parameters
&nbsp;<dl><dt>configurationString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Configuration string to be validated.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Port property is missing.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Port property value is not between <a href="F_GSF_Communication_Transport_PortRangeLow">PortRangeLow</a> and <a href="F_GSF_Communication_Transport_PortRangeHigh">PortRangeHigh</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Communication_ZeroMQServer">ZeroMQServer Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />