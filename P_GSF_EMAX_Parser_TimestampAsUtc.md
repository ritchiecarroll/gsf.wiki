# Parser.TimestampAsUtc Property 
 

Attempts to get current timestamp converted to UTC.

**Namespace:**&nbsp;<a href="N_GSF_EMAX">GSF.EMAX</a><br />**Assembly:**&nbsp;GSF.EMAX (in GSF.EMAX.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> TimestampAsUtc { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property TimestampAsUtc As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> TimestampAsUtc {
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> get ();
}
```

**F#**<br />
``` F#
member TimestampAsUtc : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_TimestampAsUtc();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>

## Remarks
This will only be accurate if timezone configured in device matches IRIG clock.

## See Also


#### Reference
<a href="T_GSF_EMAX_Parser">Parser Class</a><br /><a href="N_GSF_EMAX">GSF.EMAX Namespace</a><br />