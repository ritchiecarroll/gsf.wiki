# StateRecordDataPoint Constructor (Int32, TimeTag, Single, Quality)
 

Initializes a new instance of the <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public StateRecordDataPoint(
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
StateRecordDataPoint(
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
        quality : <a href="T_GSF_Historian_Quality">Quality</a> -> StateRecordDataPoint
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.StateRecordDataPoint = function(historianID, time, value, quality);
```


#### Parameters
&nbsp;<dl><dt>historianID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Historian identifier of <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a>.</dd><dt>time</dt><dd>Type: <a href="T_GSF_Historian_TimeTag">GSF.Historian.TimeTag</a><br /><a href="T_GSF_Historian_TimeTag">TimeTag</a> of <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a>.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />Floating-point value of <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a>.</dd><dt>quality</dt><dd>Type: <a href="T_GSF_Historian_Quality">GSF.Historian.Quality</a><br /><a href="T_GSF_Historian_Quality">Quality</a> of <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint Class</a><br /><a href="Overload_GSF_Historian_Files_StateRecordDataPoint__ctor">StateRecordDataPoint Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />