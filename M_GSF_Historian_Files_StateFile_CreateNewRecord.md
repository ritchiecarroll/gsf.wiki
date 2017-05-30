# StateFile.CreateNewRecord Method 
 

Creates a new <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> with the specified *recordIndex*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> CreateNewRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex
)
```

**VB**<br />
``` VB
Protected Overrides Function CreateNewRecord ( 
	recordIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a>^ CreateNewRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex
) override
```

**F#**<br />
``` F#
abstract CreateNewRecord : 
        recordIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> 
override CreateNewRecord : 
        recordIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> 
```

**JavaScript**<br />
``` JavaScript
function CreateNewRecord(recordIndex);
```


#### Parameters
&nbsp;<dl><dt>recordIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />1-based index of the <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a><br />A <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> object.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_StateFile">StateFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />