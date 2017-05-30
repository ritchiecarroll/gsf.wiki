# Note Class
 

Defines fundamental musical note frequencies and methods to create them.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Media.Music.Note<br />
**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class Note : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Note>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Note>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**VB**<br />
``` VB
Public Class Note
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of Note), <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of Note), 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**C++**<br />
``` C++
public ref class Note : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Note^>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Note^>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**F#**<br />
``` F#
type Note =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Note>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><Note>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.Note = function();

Type.createClass(
	'GSF.Media.Music.Note',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>);
```

The Note type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Media_Music_Note__ctor">Note</a></td><td>
Creates a new note of the specified frequency and length.</td></tr></table>&nbsp;
<a href="#note-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Damping">Damping</a></td><td>
Gets or sets the individual damping function used to lower the sound volume for this note over time. If this damping function is not defined, the damping algorithm of the song will be used for the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Dots">Dots</a></td><td>
Gets or sets the total dotted note length extensions that apply to this note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Dynamic">Dynamic</a></td><td>
Gets or sets the dynamic (i.e., volume) expressed as percentage in the range of 0 to 1 for this note. If the dynamic is set to -1, the dynamic of the song will be used.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_EndTimeIndex">EndTimeIndex</a></td><td>
Gets or sets end time index for this note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Frequency">Frequency</a></td><td>
Gets or sets frequency of this note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_ID">ID</a></td><td>
Gets or sets note ID of the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_NamedDynamic">NamedDynamic</a></td><td>
Gets or sets the named dynamic (i.e., volume) for this note. If the dynamic is undefined, the dynamic of the song will be used.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_NamedValue">NamedValue</a></td><td>
Get or sets the note value, expressed in American form, representing the length of the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_NamedValueBritish">NamedValueBritish</a></td><td>
Get or sets the note value, expressed in British form, representing the length of the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_SamplePeriod">SamplePeriod</a></td><td>
Gets or sets the sample period for this note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_StartTimeIndex">StartTimeIndex</a></td><td>
Gets or sets start time index for this note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Timbre">Timbre</a></td><td>
Gets or sets the individual tibre function used to synthesize the sounds for this note (i.e., the instrument). If this timbre function is not defined, the timbre of the song will be used for the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Value">Value</a></td><td>
Get or sets the relative note value representing the length of the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_ValueTime">ValueTime</a></td><td>
Gets the cached note value time, in seconds, calculated from a call to <a href="M_GSF_Media_Music_Note_CalculateValueTime">CalculateValueTime(Tempo)</a>.</td></tr></table>&nbsp;
<a href="#note-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Note_CalculateValueTime">CalculateValueTime</a></td><td>
Calculates the actual time duration, in seconds, for the specified tempo that the note value will last. For example, if tempo is M.M. 120 quarter-notes per minte, then each quarter-note would last a half-second.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Note_CompareTo_1">CompareTo(Object)</a></td><td>
Notes are compared by frequency, then by value (i.e., duration).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Note_CompareTo">CompareTo(Note)</a></td><td>
Notes are compared by frequency, then by value (i.e., duration).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Note_Equals_1">Equals(Object)</a></td><td>
Returns True if the frequency and value of this note equals the frequency and value of the specified other note.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Note_Equals">Equals(Note)</a></td><td>
Returns True if the frequency and value of this note equals the frequency and value of the specified other note.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Note_GetFrequency_1">GetFrequency(String)</a></td><td>
Gets the specified note frequency.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Note_GetFrequency">GetFrequency(Char, Int32, Boolean)</a></td><td>
Gets the specified note frequency.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Note_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current Note.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Note_GetNextID">GetNextID</a></td><td>
Gets the next note ID in sequence after the specified note ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Note_GetPreviousID">GetPreviousID</a></td><td>
Gets the previous note ID in sequence before the specified note ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Note_NamedValueIndex">NamedValueIndex</a></td><td>
Returns closest note value index (for <a href="T_GSF_Media_Music_NoteValue">NoteValue</a> or <a href="T_GSF_Media_Music_NoteValueBritish">NoteValueBritish</a>) given the relative duration of a note.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Note_ToString">ToString</a></td><td>
Returns a string representation for the note.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#note-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Note_op_Equality">Equality</a></td><td>
Compares two Note frequencies and values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Note_op_GreaterThan">GreaterThan</a></td><td>
Returns true if left Note timestamp is greater than right Note.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Note_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Returns true if left Note timestamp is greater than or equal to right Note.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Note_op_Inequality">Inequality</a></td><td>
Compares two Note frequencies and values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Note_op_LessThan">LessThan</a></td><td>
Returns true if left Note timestamp is less than right Note.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Note_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Returns true if left Note timestamp is less than or equal to right Note.</td></tr></table>&nbsp;
<a href="#note-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A0">A0</a></td><td>
Fundamental frequency for note A0.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A0S">A0S</a></td><td>
Fundamental frequency for note A0#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A1">A1</a></td><td>
Fundamental frequency for note A1.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A1S">A1S</a></td><td>
Fundamental frequency for note A1#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A2">A2</a></td><td>
Fundamental frequency for note A2.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A2S">A2S</a></td><td>
Fundamental frequency for note A2#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A3">A3</a></td><td>
Fundamental frequency for note A3.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A3S">A3S</a></td><td>
Fundamental frequency for note A3#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A4">A4</a></td><td>
Fundamental frequency for note A4.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A4S">A4S</a></td><td>
Fundamental frequency for note A4#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A5">A5</a></td><td>
Fundamental frequency for note A5.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A5S">A5S</a></td><td>
Fundamental frequency for note A5#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A6">A6</a></td><td>
Fundamental frequency for note A6.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A6S">A6S</a></td><td>
Fundamental frequency for note A6#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A7">A7</a></td><td>
Fundamental frequency for note A7.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_A7S">A7S</a></td><td>
Fundamental frequency for note A7#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_B0">B0</a></td><td>
Fundamental frequency for note B0.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_B1">B1</a></td><td>
Fundamental frequency for note B1.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_B2">B2</a></td><td>
Fundamental frequency for note B2.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_B3">B3</a></td><td>
Fundamental frequency for note B3.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_B4">B4</a></td><td>
Fundamental frequency for note B4.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_B5">B5</a></td><td>
Fundamental frequency for note B5.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_B6">B6</a></td><td>
Fundamental frequency for note B6.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_B7">B7</a></td><td>
Fundamental frequency for note B7.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C0">C0</a></td><td>
Fundamental frequency for note C0.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C0S">C0S</a></td><td>
Fundamental frequency for note C0#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C1">C1</a></td><td>
Fundamental frequency for note C1.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C1S">C1S</a></td><td>
Fundamental frequency for note C1#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C2">C2</a></td><td>
Fundamental frequency for note C2.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C2S">C2S</a></td><td>
Fundamental frequency for note C2#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C3">C3</a></td><td>
Fundamental frequency for note C3.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C3S">C3S</a></td><td>
Fundamental frequency for note C3#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C4">C4</a></td><td>
Fundamental frequency for note C4 - Middle C.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C4S">C4S</a></td><td>
Fundamental frequency for note C4#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C5">C5</a></td><td>
Fundamental frequency for note C5.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C5S">C5S</a></td><td>
Fundamental frequency for note C5#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C6">C6</a></td><td>
Fundamental frequency for note C6.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C6S">C6S</a></td><td>
Fundamental frequency for note C6#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C7">C7</a></td><td>
Fundamental frequency for note C7.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C7S">C7S</a></td><td>
Fundamental frequency for note C7#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C8">C8</a></td><td>
Fundamental frequency for note C8.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_C8S">C8S</a></td><td>
Fundamental frequency for note C8#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D0">D0</a></td><td>
Fundamental frequency for note D0.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D0S">D0S</a></td><td>
Fundamental frequency for note D0#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D1">D1</a></td><td>
Fundamental frequency for note D1.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D1S">D1S</a></td><td>
Fundamental frequency for note D1#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D2">D2</a></td><td>
Fundamental frequency for note D2.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D2S">D2S</a></td><td>
Fundamental frequency for note D2#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D3">D3</a></td><td>
Fundamental frequency for note D3.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D3S">D3S</a></td><td>
Fundamental frequency for note D3#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D4">D4</a></td><td>
Fundamental frequency for note D4.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D4S">D4S</a></td><td>
Fundamental frequency for note D4#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D5">D5</a></td><td>
Fundamental frequency for note D5.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D5S">D5S</a></td><td>
Fundamental frequency for note D5#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D6">D6</a></td><td>
Fundamental frequency for note D6.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D6S">D6S</a></td><td>
Fundamental frequency for note D6#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D7">D7</a></td><td>
Fundamental frequency for note D7.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D7S">D7S</a></td><td>
Fundamental frequency for note D7#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D8">D8</a></td><td>
Fundamental frequency for note D8.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_D8S">D8S</a></td><td>
Fundamental frequency for note D8#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_E0">E0</a></td><td>
Fundamental frequency for note E0.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_E1">E1</a></td><td>
Fundamental frequency for note E1.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_E2">E2</a></td><td>
Fundamental frequency for note E2.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_E3">E3</a></td><td>
Fundamental frequency for note E3.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_E4">E4</a></td><td>
Fundamental frequency for note E4.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_E5">E5</a></td><td>
Fundamental frequency for note E5.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_E6">E6</a></td><td>
Fundamental frequency for note E6.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_E7">E7</a></td><td>
Fundamental frequency for note E7.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F0">F0</a></td><td>
Fundamental frequency for note F0.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F0S">F0S</a></td><td>
Fundamental frequency for note F0#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F1">F1</a></td><td>
Fundamental frequency for note F1.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F1S">F1S</a></td><td>
Fundamental frequency for note F1#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F2">F2</a></td><td>
Fundamental frequency for note F2.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F2S">F2S</a></td><td>
Fundamental frequency for note F2#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F3">F3</a></td><td>
Fundamental frequency for note F3.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F3S">F3S</a></td><td>
Fundamental frequency for note F3#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F4">F4</a></td><td>
Fundamental frequency for note F4.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F4S">F4S</a></td><td>
Fundamental frequency for note F4#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F5">F5</a></td><td>
Fundamental frequency for note F5.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F5S">F5S</a></td><td>
Fundamental frequency for note F5#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F6">F6</a></td><td>
Fundamental frequency for note F6.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F6S">F6S</a></td><td>
Fundamental frequency for note F6#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F7">F7</a></td><td>
Fundamental frequency for note F7.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_F7S">F7S</a></td><td>
Fundamental frequency for note F7#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G0">G0</a></td><td>
Fundamental frequency for note G0.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G0S">G0S</a></td><td>
Fundamental frequency for note G0#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G1">G1</a></td><td>
Fundamental frequency for note G1.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G1S">G1S</a></td><td>
Fundamental frequency for note G1#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G2">G2</a></td><td>
Fundamental frequency for note G2.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G2S">G2S</a></td><td>
Fundamental frequency for note G2#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G3">G3</a></td><td>
Fundamental frequency for note G3.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G3S">G3S</a></td><td>
Fundamental frequency for note G3#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G4">G4</a></td><td>
Fundamental frequency for note G4.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G4S">G4S</a></td><td>
Fundamental frequency for note G4#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G5">G5</a></td><td>
Fundamental frequency for note G5.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G5S">G5S</a></td><td>
Fundamental frequency for note G5#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G6">G6</a></td><td>
Fundamental frequency for note G6.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G6S">G6S</a></td><td>
Fundamental frequency for note G6#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G7">G7</a></td><td>
Fundamental frequency for note G7.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_G7S">G7S</a></td><td>
Fundamental frequency for note G7#.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Music_Note_MiddleC">MiddleC</a></td><td>
Note ID for "Middle C"</td></tr></table>&nbsp;
<a href="#note-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#note-class">Back to Top</a>

## Examples
This example creates an in-memory wave file and adds notes to create a basic musical scale: 
```
using System;
using GSF.Media;
using GSF.Media.Music;

static class Program
{
    static void Main()
     {
         WaveFile waveFile = new WaveFile();
         long samplePeriod = 6 * waveFile.SampleRate;   // Compute total sample period
         int totalNotes = 15;                           // Total notes to traverse
         string noteID = Note.MiddleC;                  // Start note at middle C
         double frequency = Note.GetFrequency(noteID);  // Get frequency for middle C
         bool reverse = false;                          // Traverse notes in reverse order

         for (int sample = 0; sample < samplePeriod; sample++)
         {
             // Change notes at even intervals within the sample period
             if (sample > 0 && (sample % (samplePeriod / totalNotes)) == 0)
             {
                 if (reverse)
                 {
                     noteID = Note.GetPreviousID(noteID, false);
                     frequency = Note.GetFrequency(noteID);
                 }
                 else
                 {
                     noteID = Note.GetNextID(noteID, false);
                     frequency = Note.GetFrequency(noteID);
                 }

                 // Go back down the scale after C5
                 if (noteID == "C5")
                     reverse = true;
             }

             waveFile.AddSample(Timbre.BasicNote(frequency, sample, samplePeriod, waveFile.SampleRate) * 4500);
         }

         waveFile.Play();
         Console.ReadKey();
     }
}
```


## See Also


#### Reference
<a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />