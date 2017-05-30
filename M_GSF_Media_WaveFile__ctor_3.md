# WaveFile Constructor (SampleRate, BitsPerSample, DataChannels, WaveFormat)
 

Creates a new empty in-memory wave file in specified audio format.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public WaveFile(
	<a href="T_GSF_Media_SampleRate">SampleRate</a> sampleRate,
	<a href="T_GSF_Media_BitsPerSample">BitsPerSample</a> bitsPerSample,
	<a href="T_GSF_Media_DataChannels">DataChannels</a> channels,
	<a href="T_GSF_Media_WaveFormat">WaveFormat</a> audioFormat
)
```

**VB**<br />
``` VB
Public Sub New ( 
	sampleRate As <a href="T_GSF_Media_SampleRate">SampleRate</a>,
	bitsPerSample As <a href="T_GSF_Media_BitsPerSample">BitsPerSample</a>,
	channels As <a href="T_GSF_Media_DataChannels">DataChannels</a>,
	audioFormat As <a href="T_GSF_Media_WaveFormat">WaveFormat</a>
)
```

**C++**<br />
``` C++
public:
WaveFile(
	<a href="T_GSF_Media_SampleRate">SampleRate</a> sampleRate, 
	<a href="T_GSF_Media_BitsPerSample">BitsPerSample</a> bitsPerSample, 
	<a href="T_GSF_Media_DataChannels">DataChannels</a> channels, 
	<a href="T_GSF_Media_WaveFormat">WaveFormat</a> audioFormat
)
```

**F#**<br />
``` F#
new : 
        sampleRate : <a href="T_GSF_Media_SampleRate">SampleRate</a> * 
        bitsPerSample : <a href="T_GSF_Media_BitsPerSample">BitsPerSample</a> * 
        channels : <a href="T_GSF_Media_DataChannels">DataChannels</a> * 
        audioFormat : <a href="T_GSF_Media_WaveFormat">WaveFormat</a> -> WaveFile
```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFile = function(sampleRate, bitsPerSample, channels, audioFormat);
```


#### Parameters
&nbsp;<dl><dt>sampleRate</dt><dd>Type: <a href="T_GSF_Media_SampleRate">GSF.Media.SampleRate</a><br />Desired sample rate.</dd><dt>bitsPerSample</dt><dd>Type: <a href="T_GSF_Media_BitsPerSample">GSF.Media.BitsPerSample</a><br />Desired bits-per-sample.</dd><dt>channels</dt><dd>Type: <a href="T_GSF_Media_DataChannels">GSF.Media.DataChannels</a><br />Desired data channels.</dd><dt>audioFormat</dt><dd>Type: <a href="T_GSF_Media_WaveFormat">GSF.Media.WaveFormat</a><br />Desired audio format.</dd></dl>

## Remarks
Consumer will need to apply appropriate data compression for non-PCM data formats.

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="Overload_GSF_Media_WaveFile__ctor">WaveFile Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />