# NoteValueExtensions.Duration Method (NoteValueBritish, NoteValueBritish, Int32)
 

Returns source note value duration in terms of given reference note value. For example, if measure size is 3/4 then reference is quarter notes and returned value will be equivalent number of quarter notes for given source note.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Duration(
	this <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> source,
	<a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> reference,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dots
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Duration ( 
	source As <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a>,
	reference As <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a>,
	dots As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Duration(
	<a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> source, 
	<a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> reference, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dots
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Duration : 
        source : <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> * 
        reference : <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a> * 
        dots : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.NoteValueExtensions.Duration = function(source, reference, dots);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_GSF_Media_Music_NoteValueBritish">GSF.Media.Music.NoteValueBritish</a><br />Source note value.</dd><dt>reference</dt><dd>Type: <a href="T_GSF_Media_Music_NoteValueBritish">GSF.Media.Music.NoteValueBritish</a><br />Reference note value.</dd><dt>dots</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total dotted note length extensions to apply.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Duration of note value in terms of specified reference note value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Media_Music_NoteValueExtensions">NoteValueExtensions Class</a><br /><a href="Overload_GSF_Media_Music_NoteValueExtensions_Duration">Duration Overload</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />