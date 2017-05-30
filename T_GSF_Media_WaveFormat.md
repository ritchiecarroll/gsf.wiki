# WaveFormat Enumeration
 

Common WAVE audio encoding formats.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum WaveFormat
```

**VB**<br />
``` VB
Public Enumeration WaveFormat
```

**C++**<br />
``` C++
public enum class WaveFormat
```

**F#**<br />
``` F#
type WaveFormat
```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFormat = function();
GSF.Media.WaveFormat.createEnum('GSF.Media.WaveFormat', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Media.WaveFormat.Unknown">**Unknown**</td><td>0</td><td>Wave format type is undefined.</td></tr><tr><td /><td target="F:GSF.Media.WaveFormat.PCM">**PCM**</td><td>1</td><td>Standard pulse-code modulation audio format</td></tr><tr><td /><td target="F:GSF.Media.WaveFormat.ADPCM">**ADPCM**</td><td>2</td><td>Adaptive differential pulse-code modulation encoding algorithm</td></tr><tr><td /><td target="F:GSF.Media.WaveFormat.IeeeFloat">**IeeeFloat**</td><td>3</td><td>Floating point PCM encoding algorithm</td></tr><tr><td /><td target="F:GSF.Media.WaveFormat.ALaw">**ALaw**</td><td>6</td><td>A-law encoding algorithm (used in Europe and the rest of the world)</td></tr><tr><td /><td target="F:GSF.Media.WaveFormat.MuLaw">**MuLaw**</td><td>7</td><td>μ-law encoding algorithm (used in North America and Japan)</td></tr><tr><td /><td target="F:GSF.Media.WaveFormat.DTS">**DTS**</td><td>8</td><td>Decode Timestamp encoding algorithm (used in MPEG-coded multimedia)</td></tr><tr><td /><td target="F:GSF.Media.WaveFormat.DRM">**DRM**</td><td>9</td><td>Digital Rights Management encoded format (for digital-audio content protected by Microsoft DRM).</td></tr><tr><td /><td target="F:GSF.Media.WaveFormat.Mpeg">**Mpeg**</td><td>80</td><td>MPEG Audio is a family of open standards for compressed audio that includes MP2, MP3 and AAC.</td></tr><tr><td /><td target="F:GSF.Media.WaveFormat.MpegLayer3">**MpegLayer3**</td><td>85</td><td>ISO MPEG-Layer 3 audio format.</td></tr><tr><td /><td target="F:GSF.Media.WaveFormat.WaveFormatExtensible">**WaveFormatExtensible**</td><td>65534</td><td>Use WAVEFORMATEXTENSIBLE structure.</td></tr></table>

## Remarks

Microsoft defines more than 130 different audio encoding formats for WAVE files. Only the more common formats are defined here.

Note that PCM (i.e., Pulse Code Modulation) is a universal audio encoding format. It is a very common method of storing and transmitting uncompressed digital audio. Since it is a generic format, it can be read by most any audio application similar to the way a plain text file can be read by any word-processing program. PCM is used by Audio CDs and digital audio tapes (DATs). PCM is also a very common format for AIFF and WAV files.


## See Also


#### Reference
<a href="N_GSF_Media">GSF.Media Namespace</a><br />