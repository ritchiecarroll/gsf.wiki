# DigitalDefinition.GetLabel Method 
 

Gets the individual labels for specified bit in this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DigitalDefinition">DigitalDefinition</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetLabel(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**VB**<br />
``` VB
Public Function GetLabel ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetLabel(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**F#**<br />
``` F#
member GetLabel : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function GetLabel(index);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of desired bit label to access.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> value of the label corresponding to the parameter.

## Remarks

In the final version of the protocol each digital bit can be labeled, but we read them out as one big string in the "Label" property so this property allows individual access to each label.

Note that the draft 6 implementation of the protocol supports one label for all 16-bits, however draft 7 (i.e., version 1) supports a label for each of the 16 bits.


## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_DigitalDefinition">DigitalDefinition Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />