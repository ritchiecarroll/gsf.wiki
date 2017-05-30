# ArchiveDataBlockPointerExtensions.Matches Method 
 

Tests if the *dataBlockPointer* matches the specified search criteria.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Matches(
	this <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a> dataBlockPointer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID,
	<a href="T_GSF_Historian_TimeTag">TimeTag</a> startTime,
	<a href="T_GSF_Historian_TimeTag">TimeTag</a> endTime
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Matches ( 
	dataBlockPointer As <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>,
	historianID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	startTime As <a href="T_GSF_Historian_TimeTag">TimeTag</a>,
	endTime As <a href="T_GSF_Historian_TimeTag">TimeTag</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Matches(
	<a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>^ dataBlockPointer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID, 
	<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ startTime, 
	<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ endTime
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Matches : 
        dataBlockPointer : <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a> * 
        historianID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        startTime : <a href="T_GSF_Historian_TimeTag">TimeTag</a> * 
        endTime : <a href="T_GSF_Historian_TimeTag">TimeTag</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.ArchiveDataBlockPointerExtensions.Matches = function(dataBlockPointer, historianID, startTime, endTime);
```


#### Parameters
&nbsp;<dl><dt>dataBlockPointer</dt><dd>Type: <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">GSF.Historian.Files.ArchiveDataBlockPointer</a><br /><a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a> to test.</dd><dt>historianID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Desired historian ID.</dd><dt>startTime</dt><dd>Type: <a href="T_GSF_Historian_TimeTag">GSF.Historian.TimeTag</a><br />Desired start time.</dd><dt>endTime</dt><dd>Type: <a href="T_GSF_Historian_TimeTag">GSF.Historian.TimeTag</a><br />Desired end time.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the specified *dataBlockPointer* is for *historianID* and falls within the *startTime* and *endTime*; otherwise `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveDataBlockPointerExtensions">ArchiveDataBlockPointerExtensions Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />