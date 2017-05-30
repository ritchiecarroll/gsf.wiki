# ChannelMetadataSorter.Compare Method 
 

Compares one metadata record to another.

**Namespace:**&nbsp;<a href="N_GSF_COMTRADE">GSF.COMTRADE</a><br />**Assembly:**&nbsp;GSF.COMTRADE (in GSF.COMTRADE.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Compare(
	<a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a> left,
	<a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a> right
)
```

**VB**<br />
``` VB
Public Function Compare ( 
	left As <a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a>,
	right As <a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Compare(
	<a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a> left, 
	<a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a> right
) sealed
```

**F#**<br />
``` F#
abstract Compare : 
        left : <a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a> * 
        right : <a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override Compare : 
        left : <a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a> * 
        right : <a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function Compare(left, right);
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_GSF_COMTRADE_ChannelMetadata">GSF.COMTRADE.ChannelMetadata</a><br />Left metadata record to compare.</dd><dt>right</dt><dd>Type: <a href="T_GSF_COMTRADE_ChannelMetadata">GSF.COMTRADE.ChannelMetadata</a><br />Right metadata record to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Comparison sort order of metadata record.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/xh5ks3b3" target="_blank">IComparer(T).Compare(T, T)</a><br />

## See Also


#### Reference
<a href="T_GSF_COMTRADE_ChannelMetadataSorter">ChannelMetadataSorter Class</a><br /><a href="N_GSF_COMTRADE">GSF.COMTRADE Namespace</a><br />