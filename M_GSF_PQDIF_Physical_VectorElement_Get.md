# VectorElement.Get Method 
 

Gets the value at the given index as the physical type defined by <a href="P_GSF_PQDIF_Physical_VectorElement_TypeOfValue">TypeOfValue</a> and returns it as a generic <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> Get(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**VB**<br />
``` VB
Public Function Get ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ Get(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**F#**<br />
``` F#
member Get : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 

```

**JavaScript**<br />
``` JavaScript
function Get(index);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the value to be retrieved.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />The value that was retrieved from the vector.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_VectorElement">VectorElement Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />