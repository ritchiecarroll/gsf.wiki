# CommonFrameHeader.DataLength Property 
 

Gets or sets the length of the data in the IEC 61850-90-5 frame (i.e., the <a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_FrameLength">FrameLength</a> minus the header length and checksum: <a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_FrameLength">FrameLength</a> - 8).

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> DataLength { get; set; }
```

**VB**<br />
``` VB
Public Property DataLength As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> DataLength {
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> value);
}
```

**F#**<br />
``` F#
member DataLength : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DataLength();
function set_DataLength(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />