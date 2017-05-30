# PacketType101DataPoint Constructor (Int32, TimeTag, Single, Quality)
 

Initializes a new instance of the <a href="T_GSF_Historian_Packets_PacketType101DataPoint">PacketType101DataPoint</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public PacketType101DataPoint(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID,
	<a href="T_GSF_Historian_TimeTag">TimeTag</a> time,
	<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> value,
	<a href="T_GSF_Historian_Quality">Quality</a> quality
)
```

**VB**<br />
``` VB
Public Sub New ( 
	historianID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	time As <a href="T_GSF_Historian_TimeTag">TimeTag</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>,
	quality As <a href="T_GSF_Historian_Quality">Quality</a>
)
```

**C++**<br />
``` C++
public:
PacketType101DataPoint(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID, 
	<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ time, 
	<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> value, 
	<a href="T_GSF_Historian_Quality">Quality</a> quality
)
```

**F#**<br />
``` F#
new : 
        historianID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        time : <a href="T_GSF_Historian_TimeTag">TimeTag</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float32</a> * 
        quality : <a href="T_GSF_Historian_Quality">Quality</a> -> PacketType101DataPoint
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Packets.PacketType101DataPoint = function(historianID, time, value, quality);
```


#### Parameters
&nbsp;<dl><dt>historianID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Historian identifier of <a href="T_GSF_Historian_Packets_PacketType101DataPoint">PacketType101DataPoint</a>.</dd><dt>time</dt><dd>Type: <a href="T_GSF_Historian_TimeTag">GSF.Historian.TimeTag</a><br /><a href="T_GSF_Historian_TimeTag">TimeTag</a> of <a href="T_GSF_Historian_Packets_PacketType101DataPoint">PacketType101DataPoint</a>.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />Floating-point value of <a href="T_GSF_Historian_Packets_PacketType101DataPoint">PacketType101DataPoint</a>.</dd><dt>quality</dt><dd>Type: <a href="T_GSF_Historian_Quality">GSF.Historian.Quality</a><br /><a href="T_GSF_Historian_Quality">Quality</a> of <a href="T_GSF_Historian_Packets_PacketType101DataPoint">PacketType101DataPoint</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_PacketType101DataPoint">PacketType101DataPoint Class</a><br /><a href="Overload_GSF_Historian_Packets_PacketType101DataPoint__ctor">PacketType101DataPoint Overload</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />