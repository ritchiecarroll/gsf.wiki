# CorrectiveParser.CalculatedTimestampAsUtc Property 
 

Attempts to get calculated timestamp of current record converted to UTC.

**Namespace:**&nbsp;<a href="N_GSF_EMAX">GSF.EMAX</a><br />**Assembly:**&nbsp;GSF.EMAX (in GSF.EMAX.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> CalculatedTimestampAsUtc { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property CalculatedTimestampAsUtc As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> CalculatedTimestampAsUtc {
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> get ();
}
```

**F#**<br />
``` F#
member CalculatedTimestampAsUtc : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_CalculatedTimestampAsUtc();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>

## Remarks
This will only be accurate if timezone configured in device matches IRIG clock.

## See Also


#### Reference
<a href="T_GSF_EMAX_CorrectiveParser">CorrectiveParser Class</a><br /><a href="N_GSF_EMAX">GSF.EMAX Namespace</a><br />