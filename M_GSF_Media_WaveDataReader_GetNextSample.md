# WaveDataReader.GetNextSample Method 
 

Reads and returns the next sample from the stream.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>[] GetNextSample()
```

**VB**<br />
``` VB
Public Function GetNextSample As <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>()
```

**C++**<br />
``` C++
public:
array<<a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>^>^ GetNextSample()
```

**F#**<br />
``` F#
member GetNextSample : unit -> <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>[] 

```

**JavaScript**<br />
``` JavaScript
function GetNextSample();
```


#### Return Value
Type: <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>[]<br />The next sample from the stream. The sample is returned as an array of <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>s. Each LittleBinaryValue represents a different channel. A return value of null indicates the end of stream has been reached.

## See Also


#### Reference
<a href="T_GSF_Media_WaveDataReader">WaveDataReader Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />