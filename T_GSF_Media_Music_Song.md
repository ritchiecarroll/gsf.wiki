# Song Class
 

Allows creation of a synthesized musical score storing the resultant song in an in-memory wave file for play back or saving music to disk.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Media_WaveFile">GSF.Media.WaveFile</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Media.Music.Song<br />
**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class Song : <a href="T_GSF_Media_WaveFile">WaveFile</a>
```

**VB**<br />
``` VB
Public Class Song
	Inherits <a href="T_GSF_Media_WaveFile">WaveFile</a>
```

**C++**<br />
``` C++
public ref class Song : public <a href="T_GSF_Media_WaveFile">WaveFile</a>
```

**F#**<br />
``` F#
type Song =  
    class
        inherit <a href="T_GSF_Media_WaveFile">WaveFile</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.Song = function();

Type.createClass(
	'GSF.Media.Music.Song',
	<a href="T_GSF_Media_WaveFile">GSF.Media.WaveFile</a>);
```

The Song type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song__ctor">Song()</a></td><td>
Creates a new song with a 3/4 measure size, a tempo of 240 quarter-notes per minute, mezzo-forte prevailing dynamic level, using a basic note timbre and standard CD-quality settings for the underlying sound file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song__ctor_1">Song(SampleRate, BitsPerSample, DataChannels)</a></td><td>
Creates a new song with a 3/4 measure size, a tempo of 240 quarter-notes per minute, mezzo-forte prevailing dynamic level, using a basic note timbre and the specified audio format settings.</td></tr></table>&nbsp;
<a href="#song-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_AmplitudeScalar">AmplitudeScalar</a></td><td>
Returns the amplitude scalar for the given bits per sample of the WaveFile (i.e., maximum value for given <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a>).
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_AudioFormat">AudioFormat</a></td><td>
Gets or sets audio format used by the <a href="T_GSF_Media_WaveFile">WaveFile</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_AudioLength">AudioLength</a></td><td>
Gets calculated audio length.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Song_BeatTime">BeatTime</a></td><td>
Returns the time for a single beat.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a></td><td>
Gets or sets number of bits-per-sample in the <a href="T_GSF_Media_WaveFile">WaveFile</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_BlockAlignment">BlockAlignment</a></td><td>
Gets or sets the block size of a complete sample of data (i.e., samples for all channels of data at one instant in time).
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_ByteRate">ByteRate</a></td><td>
Gets or sets the byte rate used for buffer estimation.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_Channels">Channels</a></td><td>
Gets or sets number of audio channels in the <a href="T_GSF_Media_WaveFile">WaveFile</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Song_Damping">Damping</a></td><td>
Gets or sets the default damping function used to lower the sound volume of the added notes over time. This damping function will be used if no other function is specified when adding notes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_DataChunk">DataChunk</a></td><td>
Gets or sets the <a href="T_GSF_Media_WaveDataChunk">WaveDataChunk</a> of this <a href="T_GSF_Media_WaveFile">WaveFile</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Song_Dynamic">Dynamic</a></td><td>
Gets or sets the prevailing dynamic (i.e., volume) expressed as percentage in the range of 0 to 1 for the song. Individual notes can choose to override this dynamic.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_ExtraParameters">ExtraParameters</a></td><td>
Gets or sets any extra parameters defined in the format header of the <a href="T_GSF_Media_WaveFile">WaveFile</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_ExtraParametersSize">ExtraParametersSize</a></td><td>
Gets the size of the <a href="P_GSF_Media_WaveFile_ExtraParameters">ExtraParameters</a> buffer, if defined.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_FormatChunk">FormatChunk</a></td><td>
Gets or sets the <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a> of this <a href="T_GSF_Media_WaveFile">WaveFile</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_HeaderChunk">HeaderChunk</a></td><td>
Gets or sets the <a href="T_GSF_Media_RiffHeaderChunk">RiffHeaderChunk</a> of this <a href="T_GSF_Media_WaveFile">WaveFile</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_InfoChunk">InfoChunk</a></td><td>
Gets the <a href="T_GSF_Media_ListInfoChunk">ListInfoChunk</a> of this <a href="T_GSF_Media_WaveFile">WaveFile</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_InfoStrings">InfoStrings</a></td><td>
Gets list of info strings available in this <a href="T_GSF_Media_WaveFile">WaveFile</a> if any were available during load; otherwise an empty dictionary.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Song_InterNoteDelay">InterNoteDelay</a></td><td>
Injects specified rest time, in seconds, between notes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Song_MeasureSize">MeasureSize</a></td><td>
Gets current measure size or defines a new measure size for the song.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Song_NamedDynamic">NamedDynamic</a></td><td>
Gets or sets the prevailing named dynamic (i.e., volume) for the song. Individual notes can choose to override this dynamic.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_SampleBlocks">SampleBlocks</a></td><td>
Accesses each individual block of sample data indexed by time.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_SampleRate">SampleRate</a></td><td>
Gets or sets the sample rate (i.e., the number of samples per second) defined in the <a href="T_GSF_Media_WaveFile">WaveFile</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Song_Tempo">Tempo</a></td><td>
Gets current tempo or defines a new tempo for the song.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Song_Timbre">Timbre</a></td><td>
Gets or sets the default tibre function used to synthesize the sounds of the added notes (i.e., the instrument). This timbre function will be used if no other function is specified when adding notes.</td></tr></table>&nbsp;
<a href="#song-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song_AddNotes">AddNotes</a></td><td>
Add a series of notes to the song.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song_AddPhrase">AddPhrase</a></td><td>
Add a predefined phrase of notes to the song.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song_AddRest_4">AddRest(Double)</a></td><td>
Add a rest for the given length for the current beat.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song_AddRest">AddRest(NoteValue)</a></td><td>
Add a rest for the given length for the current beat.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song_AddRest_2">AddRest(NoteValueBritish)</a></td><td>
Add a rest for the given length for the current beat.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song_AddRest_1">AddRest(NoteValue, Int32)</a></td><td>
Add a rest for the given length for the current beat.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song_AddRest_3">AddRest(NoteValueBritish, Int32)</a></td><td>
Add a rest for the given length for the current beat.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_AddSample">AddSample</a></td><td>
Add the sample to the wave file.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_AddSampleBlock">AddSampleBlock</a></td><td>
Adds a block of samples in native format to the wave file (e.g., if <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> = 16, parameters need to be Int16 values). Note that <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a> parameter type is implicitly castable to common native types, including floating points.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_AddSamples">AddSamples</a></td><td>
Adds a series of samples, one per channel, to the wave file.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_CastSample">CastSample</a></td><td>
Casts sample value to its equivalent native type based on defined <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> and <a href="P_GSF_Media_WaveFile_AudioFormat">AudioFormat</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_Clone">Clone</a></td><td>
Creates a deeply cloned copy of the <a href="T_GSF_Media_WaveFile">WaveFile</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song_Finish">Finish</a></td><td>
Called when there are no more notes to add.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_GetSampleTypeCode">GetSampleTypeCode</a></td><td>
Determines sample data type code based on defined <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> and <a href="P_GSF_Media_WaveFile_AudioFormat">AudioFormat</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_Play">Play</a></td><td>
Plays the wave file using <a href="http://msdn2.microsoft.com/en-us/library/ms143766" target="_blank">SoundPlayer</a>.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_Reverse">Reverse</a></td><td>
Reverses the data samples in the wave file.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_Save">Save(Stream)</a></td><td>
Saves wave file to the specified stream.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_WaveFile_Save_1">Save(String)</a></td><td>
Saves wave file to the specified file name.
 (Inherited from <a href="T_GSF_Media_WaveFile">WaveFile</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song_SetCrescendoDynamic">SetCrescendoDynamic</a></td><td>
Starts crescendo dynamic over the range of the specified number of beats.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Music_Song_SetDiminuendoDynamic">SetDiminuendoDynamic</a></td><td>
Starts diminuendo dynamic over the range of the specified number of beats.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#song-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#song-class">Back to Top</a>

## Examples
This example generates a multi-instrument chord: 
```
using System;
using GSF.Media;
using GSF.Media.Music;

static class Program
{
    static void Main()
    {
        Song song = new Song { Damping = Damping.Linear };

        Console.WriteLine("Generating multi-instrument chord...");

        song.AddNotes
        (
            new Note { Frequency = Note.C4, Value = 4, Timbre = Timbre.EvenHarmonicSeries },
            new Note { Frequency = Note.C4, Value = 4, Timbre = Timbre.Clarinet },
            new Note { Frequency = Note.C4, Value = 4, Timbre = Timbre.Organ },
            new Note { Frequency = Note.E4, Value = 4, Timbre = Timbre.EvenHarmonicSeries },
            new Note { Frequency = Note.E4, Value = 4, Timbre = Timbre.Clarinet },
            new Note { Frequency = Note.E4, Value = 4, Timbre = Timbre.Organ },
            new Note { Frequency = Note.G4, Value = 4, Timbre = Timbre.EvenHarmonicSeries },
            new Note { Frequency = Note.G4, Value = 4, Timbre = Timbre.SimulatedClarinet },
            new Note { Frequency = Note.G4, Value = 4, Timbre = Timbre.SimulatedOrgan }
        );

        song.Finish();

        Console.WriteLine("Saving chord to disk...");
        song.Save("MajorTriad.wav");

        Console.WriteLine("Playing chord...");
        song.Play();

        Console.ReadKey();
    }
}
```
 This example generates a familiar tune, plays the song and saves it to disk: 
```
// Add reference to System.Speech
using System;
using System.IO;
using GSF.Media;
using GSF.Media.Music;
using System.Speech;
using System.Speech.Synthesis;
using System.Speech.AudioFormat;

static class Program
{
    static void Main()
    {
        Console.WriteLine("Synthesizing speech...");
        WaveFile speech = CreateSynthesizedVoiceOver();

        Console.WriteLine("Synthesizing song at tempo for use with speech...");

        // Define all the notes of jingle bells as a single phrase of music
        Phrase score = CreateJingleBellsScore();

        // Create one song at a slower tempo to help with speech synchronization
        Song speechTempSong = new Song { Tempo = new Tempo(160, NoteValue.Quarter) };

        // Make sure audio specifications for song and speech match
        speechTempSong.SampleRate = speech.SampleRate;
        speechTempSong.BitsPerSample = speech.BitsPerSample;
        speechTempSong.Channels = speech.Channels;

        // Add all the notes to the song
        speechTempSong.AddPhrase(score);
        speechTempSong.Finish();

        Console.WriteLine("Synthesizing song by itself at normal tempo...");

        // Create one song at a slower tempo to help with speech synchronization
        Song normalTempoSong = new Song();

        // Add all the notes to the song
        normalTempoSong.AddPhrase(score);
        normalTempoSong.Finish();

        Console.WriteLine("Saving normal tempo song to disk as \"JingleBells.wav\"...");
        normalTempoSong.Save("JingleBells.wav");

        Console.WriteLine("Combining speech with song...");
        WaveFile combined = WaveFile.Combine(speech, speechTempSong);

        Console.WriteLine("Saving combined work to disk as \"SingingComputer.wav\"...");
        combined.Save("SingingComputer.wav");

        Console.WriteLine("Playing combined work...");
        combined.Play();

        Console.ReadKey();
    }

    private static WaveFile CreateSynthesizedVoiceOver()
    {
        SpeechSynthesizer synthesizer = new SpeechSynthesizer();
        MemoryStream speechStream = new MemoryStream();
        PromptBuilder songText = new PromptBuilder();

        synthesizer.SelectVoice("Microsoft Sam");
        synthesizer.Rate = 5; // Range = -10 to +10
        synthesizer.SetOutputToWaveStream(speechStream);

        songText.AppendText("Jin - gull bells!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(3000000));
        songText.AppendText("Jin - gull bells!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(3000000));
        songText.AppendText("Jin - gull - all, theuh - way!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(12000000));
        songText.AppendText("Oh - what - fun!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(1000000));
        songText.AppendText("It - is!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(500000));
        songText.AppendText("To - ride!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(500000));
        songText.AppendText("a - one - horse!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(500000));
        songText.AppendText("Open!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(500000));
        songText.AppendText("Sleigh!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(1000000));
        songText.AppendText("A!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(2500000));
        songText.AppendText("Jin - gull bells!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(3000000));
        songText.AppendText("Jin - gull bells!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(3000000));
        songText.AppendText("Jin - gull - all, theuh - way!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(12000000));
        songText.AppendText("Oh - what - fun!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(1000000));
        songText.AppendText("It - is!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(500000));
        songText.AppendText("To - ride!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(500000));
        songText.AppendText("a - one - horse!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(500000));
        songText.AppendText("Open!", PromptEmphasis.Strong);
        songText.AppendBreak(new TimeSpan(500000));
        songText.AppendText("Sleigh.", PromptEmphasis.Reduced);

        synthesizer.Speak(songText);
        speechStream.Position = 0;
        return WaveFile.Load(speechStream);
    }

    private static Phrase CreateJingleBellsScore()
    {
        Phrase score = new Phrase();
        Phrase passage = new Phrase();

        // Define the repeating phrase of the song
        passage.AddNotes
        (
            new Note { Frequency = Note.B3, NamedValue = NoteValue.Quarter },
            new Note { Frequency = Note.C3, NamedValue = NoteValue.Whole }
        );
        passage.AddNotes(new Note { Frequency = Note.B3, NamedValue = NoteValue.Quarter });
        passage.AddNotes(new Note { Frequency = Note.B3, NamedValue = NoteValue.Half });

        passage.AddNotes
        (
            new Note { Frequency = Note.B3, NamedValue = NoteValue.Quarter },
            new Note { Frequency = Note.G3, NamedValue = NoteValue.Whole }
        );
        passage.AddNotes(new Note { Frequency = Note.B3, NamedValue = NoteValue.Quarter });
        passage.AddNotes(new Note { Frequency = Note.B3, NamedValue = NoteValue.Half });

        passage.AddNotes
        (
            new Note { Frequency = Note.B3, NamedValue = NoteValue.Quarter },
            new Note { Frequency = Note.C3, NamedValue = NoteValue.Whole }
        );
        passage.AddNotes(new Note { Frequency = Note.D4, NamedValue = NoteValue.Quarter });
        passage.AddNotes(new Note { Frequency = Note.G3, NamedValue = NoteValue.Quarter });
        passage.AddNotes(new Note { Frequency = Note.A3, NamedValue = NoteValue.Quarter });

        passage.AddNotes
        (
            new Note { Frequency = Note.B3, NamedValue = NoteValue.Whole },
            new Note { Frequency = Note.G3, NamedValue = NoteValue.Whole }
        );

        passage.AddNotes
        (
            new Note { Frequency = Note.C4, NamedValue = NoteValue.Quarter },
            new Note { Frequency = Note.D3, NamedValue = NoteValue.Whole }
        );
        passage.AddNotes(new Note { Frequency = Note.C4, NamedValue = NoteValue.Quarter });
        passage.AddNotes(new Note { Frequency = Note.C4, NamedValue = NoteValue.Quarter });
        passage.AddNotes(new Note { Frequency = Note.C4, NamedValue = NoteValue.Quarter });

        passage.AddNotes
        (
            new Note { Frequency = Note.C4, NamedValue = NoteValue.Quarter },
            new Note { Frequency = Note.G3, NamedValue = NoteValue.Whole }
        );
        passage.AddNotes(new Note { Frequency = Note.B3, NamedValue = NoteValue.Quarter });
        passage.AddNotes(new Note { Frequency = Note.B3, NamedValue = NoteValue.Quarter });
        passage.AddNotes(new Note { Frequency = Note.B3, NamedValue = NoteValue.Quarter });

        score.AddPhrase(passage);

        score.AddNotes
        (
            new Note { Frequency = Note.B3, NamedValue = NoteValue.Quarter },
            new Note { Frequency = Note.F3S, NamedValue = NoteValue.Whole }
        );
        score.AddNotes(new Note { Frequency = Note.A3, NamedValue = NoteValue.Quarter });
        score.AddNotes(new Note { Frequency = Note.A3, NamedValue = NoteValue.Quarter });
        score.AddNotes(new Note { Frequency = Note.B3, NamedValue = NoteValue.Quarter });

        score.AddNotes
        (
            new Note { Frequency = Note.A3, NamedValue = NoteValue.Half },
            new Note { Frequency = Note.G3, NamedValue = NoteValue.Whole }
        );
        score.AddNotes(new Note { Frequency = Note.D4, NamedValue = NoteValue.Half });

        score.AddPhrase(passage);

        score.AddNotes
        (
            new Note { Frequency = Note.D4, NamedValue = NoteValue.Quarter },
            new Note { Frequency = Note.G3, NamedValue = NoteValue.Whole },
            new Note { Frequency = Note.F3, NamedValue = NoteValue.Whole }
        );
        score.AddNotes(new Note { Frequency = Note.D4, NamedValue = NoteValue.Quarter });
        score.AddNotes(new Note { Frequency = Note.C4, NamedValue = NoteValue.Quarter });
        score.AddNotes(new Note { Frequency = Note.A3, NamedValue = NoteValue.Quarter });

        score.AddNotes
        (
            new Note { Frequency = Note.G3, NamedValue = NoteValue.Whole },
            new Note { Frequency = Note.E3, NamedValue = NoteValue.Whole }
        );

        return score;
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />