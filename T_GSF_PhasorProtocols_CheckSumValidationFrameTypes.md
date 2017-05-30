# CheckSumValidationFrameTypes Enumeration
 

Check-sum validation frame-type flags.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum CheckSumValidationFrameTypes
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration CheckSumValidationFrameTypes
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class CheckSumValidationFrameTypes
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type CheckSumValidationFrameTypes
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.CheckSumValidationFrameTypes = function();
GSF.PhasorProtocols.CheckSumValidationFrameTypes.createEnum('GSF.PhasorProtocols.CheckSumValidationFrameTypes', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.CheckSumValidationFrameTypes.NoFrames">**NoFrames**</td><td>0</td><td>Include no frame types for check-sum validation.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.CheckSumValidationFrameTypes.ConfigurationFrame">**ConfigurationFrame**</td><td>1</td><td>Include configuration frame for check-sum validation.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.CheckSumValidationFrameTypes.DataFrame">**DataFrame**</td><td>2</td><td>Include data frame for check-sum validation.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.CheckSumValidationFrameTypes.HeaderFrame">**HeaderFrame**</td><td>4</td><td>Include header frame for check-sum validation.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.CheckSumValidationFrameTypes.CommandFrame">**CommandFrame**</td><td>8</td><td>Include command frame for check-sum validation.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.CheckSumValidationFrameTypes.AllFrames">**AllFrames**</td><td>255</td><td>Include all frame types for check-sum validation.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />