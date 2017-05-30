# Song Constructor (SampleRate, BitsPerSample, DataChannels)
 

Creates a new song with a 3/4 measure size, a tempo of 240 quarter-notes per minute, mezzo-forte prevailing dynamic level, using a basic note timbre and the specified audio format settings.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Song(
	<a href="T_GSF_Media_SampleRate">SampleRate</a> sampleRate,
	<a href="T_GSF_Media_BitsPerSample">BitsPerSample</a> bitsPerSample,
	<a href="T_GSF_Media_DataChannels">DataChannels</a> channels
)
```

**VB**<br />
``` VB
Public Sub New ( 
	sampleRate As <a href="T_GSF_Media_SampleRate">SampleRate</a>,
	bitsPerSample As <a href="T_GSF_Media_BitsPerSample">BitsPerSample</a>,
	channels As <a href="T_GSF_Media_DataChannels">DataChannels</a>
)
```

**C++**<br />
``` C++
public:
Song(
	<a href="T_GSF_Media_SampleRate">SampleRate</a> sampleRate, 
	<a href="T_GSF_Media_BitsPerSample">BitsPerSample</a> bitsPerSample, 
	<a href="T_GSF_Media_DataChannels">DataChannels</a> channels
)
```

**F#**<br />
``` F#
new : 
        sampleRate : <a href="T_GSF_Media_SampleRate">SampleRate</a> * 
        bitsPerSample : <a href="T_GSF_Media_BitsPerSample">BitsPerSample</a> * 
        channels : <a href="T_GSF_Media_DataChannels">DataChannels</a> -> Song
```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.Song = function(sampleRate, bitsPerSample, channels);
```


#### Parameters
&nbsp;<dl><dt>sampleRate</dt><dd>Type: <a href="T_GSF_Media_SampleRate">GSF.Media.SampleRate</a><br />Desired sample rate</dd><dt>bitsPerSample</dt><dd>Type: <a href="T_GSF_Media_BitsPerSample">GSF.Media.BitsPerSample</a><br />Desired bits-per-sample</dd><dt>channels</dt><dd>Type: <a href="T_GSF_Media_DataChannels">GSF.Media.DataChannels</a><br />Desired data channels</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Media_Music_Song">Song Class</a><br /><a href="Overload_GSF_Media_Music_Song__ctor">Song Overload</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />