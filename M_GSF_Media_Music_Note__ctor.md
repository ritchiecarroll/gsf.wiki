# Note Constructor 
 

Creates a new note of the specified frequency and length.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Note()
```

**VB**<br />
``` VB
Public Sub New
```

**C++**<br />
``` C++
public:
Note()
```

**F#**<br />
``` F#
new : unit -> Note
```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.Note = function();
```


## Remarks

Default note will be rest (zero frequency), quarter note.

It is expected that <a href="T_GSF_Media_Music_Note">Note</a> objects will be constructed using object intializers.


## Examples

```
// Create a 3/8th length, middle C note
Note note1 = new Note { Frequency = Note.C4, NamedValue = NoteValue.Quarter, Dots = 1 };

// Create a 1/8th length, E above middle C note
Note note2 = new Note { ID = "E4", NamedValueBritish = NoteValueBritish.Quaver };

// Create a whole length, F# above middle C note, "p" soft dynamic
Note note3 = new Note { Frequency = Note.F4S, Value = 1.0, NamedDynamic = Dynamic.Piano };
```


## See Also


#### Reference
<a href="T_GSF_Media_Music_Note">Note Class</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />