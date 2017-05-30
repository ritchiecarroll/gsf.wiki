# ArchiveDataBlockPointer.CompareTo Method 
 

Compares the current <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a> object to *obj*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> obj
)
```

**VB**<br />
``` VB
Public Overridable Function CompareTo ( 
	obj As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ obj
)
```

**F#**<br />
``` F#
abstract CompareTo : 
        obj : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override CompareTo : 
        obj : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function CompareTo(obj);
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Object against which the current <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a> object is to be compared.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Negative value if the current <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a> object is less than *obj*, Zero if the current <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a> object is equal to *obj*, Positive value if the current <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a> object is greater than *obj*.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/4ah99705" target="_blank">IComparable.CompareTo(Object)</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />