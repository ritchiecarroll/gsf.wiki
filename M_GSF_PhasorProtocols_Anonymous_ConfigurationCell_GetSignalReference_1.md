# ConfigurationCell.GetSignalReference Method (SignalKind, Int32, Int32)
 

Get signal reference for specified <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> and *index*.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetSignalReference(
	<a href="T_GSF_Units_EE_SignalKind">SignalKind</a> type,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**VB**<br />
``` VB
Public Function GetSignalReference ( 
	type As <a href="T_GSF_Units_EE_SignalKind">SignalKind</a>,
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetSignalReference(
	<a href="T_GSF_Units_EE_SignalKind">SignalKind</a> type, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**F#**<br />
``` F#
member GetSignalReference : 
        type : <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function GetSignalReference(type, index, count);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="T_GSF_Units_EE_SignalKind">GSF.Units.EE.SignalKind</a><br /><a href="T_GSF_Units_EE_SignalKind">SignalKind</a> to request signal reference for.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> to request signal reference for.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of signals defined for this <a href="T_GSF_Units_EE_SignalKind">SignalKind</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Signal reference of given <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> and *index*.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">ConfigurationCell Class</a><br /><a href="Overload_GSF_PhasorProtocols_Anonymous_ConfigurationCell_GetSignalReference">GetSignalReference Overload</a><br /><a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous Namespace</a><br />