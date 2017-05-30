# ChannelCollectionBase(*T*).BinaryLength Property 
 

Gets the length of the <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BinaryLength { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property BinaryLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BinaryLength {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
}
```

**F#**<br />
``` F#
abstract BinaryLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
override BinaryLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_BinaryLength();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">ISupportBinaryImage.BinaryLength</a><br />

## Remarks
The length of the <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a> binary image is the combined length of all the items in the collection.<br /> The default implementation assumes all <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> items in the collection have the same length, hence the value returned is the <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> of the first item in the collection times the <a href="http://msdn2.microsoft.com/en-us/library/27b47ht3" target="_blank">Count</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />