# CommonFrameHeader.DataLength Property 
 

Gets the length of the data in the SEL Fast Message frame (i.e., the <a href="P_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_FrameSize">FrameSize</a> minus the <a href="F_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader_HeaderLength">HeaderLength</a> and checksum) of this <a href="T_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader">CommonFrameHeader</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> DataLength { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property DataLength As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> DataLength {
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> get ();
}
```

**F#**<br />
``` F#
member DataLength : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_DataLength();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />