# Schema.Version Property 
 

Gets or sets version number of the IEEE Std C37.111 used by this <a href="T_GSF_COMTRADE_Schema">Schema</a>.

**Namespace:**&nbsp;<a href="N_GSF_COMTRADE">GSF.COMTRADE</a><br />**Assembly:**&nbsp;GSF.COMTRADE (in GSF.COMTRADE.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Version { get; set; }
```

**VB**<br />
``` VB
Public Property Version As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Version {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member Version : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Version();
function set_Version(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Only IEEE Std C37.111 version 1999 is supported by this implementation of the phasor data schema.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_COMTRADE_Schema">Schema Class</a><br /><a href="N_GSF_COMTRADE">GSF.COMTRADE Namespace</a><br />