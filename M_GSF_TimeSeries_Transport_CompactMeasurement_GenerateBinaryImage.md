# CompactMeasurement.GenerateBinaryImage Method 
 

Generates binary image of the <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a> and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> GenerateBinaryImage(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
)
```

**VB**<br />
``` VB
Public Function GenerateBinaryImage ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> GenerateBinaryImage(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
) sealed
```

**F#**<br />
``` F#
abstract GenerateBinaryImage : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override GenerateBinaryImage : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function GenerateBinaryImage(buffer, startIndex);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer used to hold generated binary image of the source object.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0-based starting index in the *buffer* to start writing.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of bytes written to the *buffer*.

#### Implements
<a href="M_GSF_Parsing_ISupportBinaryImage_GenerateBinaryImage">ISupportBinaryImage.GenerateBinaryImage(Byte[], Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*buffer* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* or <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> is less than 0 -or- *startIndex* and <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> will exceed *buffer* length.</td></tr></table>

## Remarks

Field: Bytes: <br /> -------- -------<br /> Flags 1 <br /> ID 2 <br /> Value 4 <br /> [Time] 2? <br />

Constant Length = 7<br /> Variable Length = 0, 2, 4 or 8 (i.e., total size is 7, 9, 11 or 15)


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />