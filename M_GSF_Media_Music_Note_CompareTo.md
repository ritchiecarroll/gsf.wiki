# Note.CompareTo Method (Note)
 

Notes are compared by frequency, then by value (i.e., duration).

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="T_GSF_Media_Music_Note">Note</a> other
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	other As <a href="T_GSF_Media_Music_Note">Note</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="T_GSF_Media_Music_Note">Note</a>^ other
) sealed
```

**F#**<br />
``` F#
abstract CompareTo : 
        other : <a href="T_GSF_Media_Music_Note">Note</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override CompareTo : 
        other : <a href="T_GSF_Media_Music_Note">Note</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function CompareTo(other);
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_GSF_Media_Music_Note">GSF.Media.Music.Note</a><br />A <a href="T_GSF_Media_Music_Note">Note</a> that is compared against.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> that indicates: this object is greater than if 1, equal to if 0, or less than if -1.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## See Also


#### Reference
<a href="T_GSF_Media_Music_Note">Note Class</a><br /><a href="Overload_GSF_Media_Music_Note_CompareTo">CompareTo Overload</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />