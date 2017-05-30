# ServerBase.ValidateConfigurationString Method 
 

When overridden in a derived class, validates the specified *configurationString*.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected abstract void ValidateConfigurationString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configurationString
)
```

**VB**<br />
``` VB
Protected MustOverride Sub ValidateConfigurationString ( 
	configurationString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
virtual void ValidateConfigurationString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configurationString
) abstract
```

**F#**<br />
``` F#
abstract ValidateConfigurationString : 
        configurationString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ValidateConfigurationString(configurationString);
```


#### Parameters
&nbsp;<dl><dt>configurationString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The configuration string to be validated.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />