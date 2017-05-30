# CorrectiveParser.FileName Property 
 

Gets or sets EMAX data filename.

**Namespace:**&nbsp;<a href="N_GSF_EMAX">GSF.EMAX</a><br />**Assembly:**&nbsp;GSF.EMAX (in GSF.EMAX.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> FileName { get; set; }
```

**VB**<br />
``` VB
Public Property FileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ FileName {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
member FileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_FileName();
function set_FileName(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
If there are more than one data files in a set (e.g., RCL/RCU), this should be set to first file name in the set, e.g., DATA123.RCL.

## See Also


#### Reference
<a href="T_GSF_EMAX_CorrectiveParser">CorrectiveParser Class</a><br /><a href="N_GSF_EMAX">GSF.EMAX Namespace</a><br />