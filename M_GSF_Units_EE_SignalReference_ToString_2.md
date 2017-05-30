# SignalReference.ToString Method (String, SignalKind, Int32)
 

Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the specified *acronym*, <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> and *index*.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> acronym,
	<a href="T_GSF_Units_EE_SignalKind">SignalKind</a> type,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**VB**<br />
``` VB
Public Shared Function ToString ( 
	acronym As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	type As <a href="T_GSF_Units_EE_SignalKind">SignalKind</a>,
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ acronym, 
	<a href="T_GSF_Units_EE_SignalKind">SignalKind</a> type, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**F#**<br />
``` F#
static member ToString : 
        acronym : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        type : <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.EE.SignalReference.ToString = function(acronym, type, index);
```


#### Parameters
&nbsp;<dl><dt>acronym</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Acronym portion of the desired <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representation.</dd><dt>type</dt><dd>Type: <a href="T_GSF_Units_EE_SignalKind">GSF.Units.EE.SignalKind</a><br /><a href="T_GSF_Units_EE_SignalKind">SignalKind</a> portion of the desired <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representation.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> portion of the desired <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representation.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the specified *acronym*, <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> and *index*.

## See Also


#### Reference
<a href="T_GSF_Units_EE_SignalReference">SignalReference Structure</a><br /><a href="Overload_GSF_Units_EE_SignalReference_ToString">ToString Overload</a><br /><a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />