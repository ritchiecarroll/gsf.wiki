# IArchive.ReadStateData Method 
 

Reads state information for the specified *historianID*.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] ReadStateData(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID
)
```

**VB**<br />
``` VB
Function ReadStateData ( 
	historianID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ ReadStateData(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID
)
```

**F#**<br />
``` F#
abstract ReadStateData : 
        historianID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 

```

**JavaScript**<br />
``` JavaScript
function ReadStateData(historianID);
```


#### Parameters
&nbsp;<dl><dt>historianID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Historian identifier.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />A <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> array containing state information.

## See Also


#### Reference
<a href="T_GSF_Historian_IArchive">IArchive Interface</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />