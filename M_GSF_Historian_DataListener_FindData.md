# DataListener.FindData Method 
 

Gets the current data for the specified *historianID*.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> FindData(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID
)
```

**VB**<br />
``` VB
Public Function FindData ( 
	historianID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^ FindData(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID
)
```

**F#**<br />
``` F#
member FindData : 
        historianID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> 

```

**JavaScript**<br />
``` JavaScript
function FindData(historianID);
```


#### Parameters
&nbsp;<dl><dt>historianID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Historian identifier whose current data is to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_IDataPoint">IDataPoint</a><br /><a href="T_GSF_Historian_IDataPoint">IDataPoint</a> if a match is found; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Historian_DataListener">DataListener Class</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />