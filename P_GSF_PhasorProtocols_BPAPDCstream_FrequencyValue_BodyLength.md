# FrequencyValue.BodyLength Property 
 

Gets the length of the <a href="P_GSF_PhasorProtocols_BPAPDCstream_FrequencyValue_BodyImage">BodyImage</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BodyLength { get; }
```

**VB**<br />
``` VB
Protected Overrides ReadOnly Property BodyLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
```

**C++**<br />
``` C++
protected:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BodyLength {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get () override;
}
```

**F#**<br />
``` F#
abstract BodyLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
override BodyLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_BodyLength();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
The base implementation assumes fixed integer values are represented as 16-bit signed integers and floating point values are represented as 32-bit single-precision floating-point values (i.e., short and float data types respectively).

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_FrequencyValue">FrequencyValue Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />