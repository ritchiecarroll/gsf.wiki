# DataFrameBase.IDCode Property 
 

Gets the numeric ID code for this <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> IDCode { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property IDCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> IDCode {
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> get () override;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> value) override;
}
```

**F#**<br />
``` F#
abstract IDCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> with get, set
override IDCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_IDCode();
function set_IDCode(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelFrame_IDCode">IChannelFrame.IDCode</a><br /><a href="P_GSF_PhasorProtocols_IChannelFrame_IDCode">IChannelFrame.IDCode</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>IDCode of a data frame is read-only, change IDCode is associated configuration frame instead.</td></tr></table>

## Remarks
This value is read-only for <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a>; assigning a value will throw an exception. Value returned is the <a href="P_GSF_PhasorProtocols_IChannelFrame_IDCode">IDCode</a> of the associated <a href="P_GSF_PhasorProtocols_DataFrameBase_ConfigurationFrame">ConfigurationFrame</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />