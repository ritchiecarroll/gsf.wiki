# Note.CompareTo Method (Object)
 

Notes are compared by frequency, then by value (i.e., duration).

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> obj
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	obj As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ obj
) sealed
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
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> that is compared against.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> that indicates: this object is greater than if 1, equal to if 0, or less than if -1.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/4ah99705" target="_blank">IComparable.CompareTo(Object)</a><br />

## See Also


#### Reference
<a href="T_GSF_Media_Music_Note">Note Class</a><br /><a href="Overload_GSF_Media_Music_Note_CompareTo">CompareTo Overload</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />