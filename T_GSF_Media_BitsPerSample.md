# BitsPerSample Enumeration
 

Typical bit sizes supported by wave files.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum BitsPerSample
```

**VB**<br />
``` VB
Public Enumeration BitsPerSample
```

**C++**<br />
``` C++
public enum class BitsPerSample
```

**F#**<br />
``` F#
type BitsPerSample
```

**JavaScript**<br />
``` JavaScript
GSF.Media.BitsPerSample = function();
GSF.Media.BitsPerSample.createEnum('GSF.Media.BitsPerSample', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Media.BitsPerSample.Bits8">**Bits8**</td><td>8</td><td>8-bits per sample</td></tr><tr><td /><td target="F:GSF.Media.BitsPerSample.Bits16">**Bits16**</td><td>16</td><td>16-bits per sample</td></tr><tr><td /><td target="F:GSF.Media.BitsPerSample.Bits24">**Bits24**</td><td>24</td><td>24-bits per sample</td></tr><tr><td /><td target="F:GSF.Media.BitsPerSample.Bits32">**Bits32**</td><td>32</td><td>32-bits per sample</td></tr></table>

## Remarks
Strictly speaking, “bits-per-sample” describes the total number of bits used to encode the amplitude (or volume) of a sampled signal. The following table describes a few typical bit ranges and their possible resolution:
&nbsp;<table><tr><th>Bit range</th><th>Resolution</th></tr><tr><td>8-bits (1 Byte)</td><td>0 to 255</td></tr><tr><td>16-bits (2 Bytes)</td><td>-32,768 to 32,767</td></tr><tr><td>24-bits (3 Bytes)</td><td>-8,388,608 to 8,388,607</td></tr><tr><td>32-bits (4 Bytes)</td><td>-2,147,483,648 to 2,147,483,647</td></tr></table>&nbsp;
The net result is that more bits you use, the more resolution you can achieve in amplitude; hence “more bits = better sound quality” however you have to compromise for technical constraints because “more bits = more required space”.

## See Also


#### Reference
<a href="N_GSF_Media">GSF.Media Namespace</a><br />