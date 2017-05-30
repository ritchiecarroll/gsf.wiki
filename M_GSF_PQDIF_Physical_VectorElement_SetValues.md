# VectorElement.SetValues Method 
 

Sets the raw bytes of the values contained by this vector.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SetValues(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] values,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset
)
```

**VB**<br />
``` VB
Public Sub SetValues ( 
	values As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	offset As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void SetValues(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ values, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset
)
```

**F#**<br />
``` F#
member SetValues : 
        values : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SetValues(values, offset);
```


#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The array that contains the raw bytes.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The offset into the array at which the values start.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_VectorElement">VectorElement Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />