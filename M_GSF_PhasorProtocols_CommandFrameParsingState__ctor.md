# CommandFrameParsingState Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_CommandFrameParsingState">CommandFrameParsingState</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommandFrameParsingState(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedBinaryLength,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dataLength,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateCheckSum
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parsedBinaryLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	dataLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	trustHeaderLength As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	validateCheckSum As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
CommandFrameParsingState(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedBinaryLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dataLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateCheckSum
)
```

**F#**<br />
``` F#
new : 
        parsedBinaryLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        dataLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        trustHeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        validateCheckSum : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> CommandFrameParsingState
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.CommandFrameParsingState = function(parsedBinaryLength, dataLength, trustHeaderLength, validateCheckSum);
```


#### Parameters
&nbsp;<dl><dt>parsedBinaryLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Binary length of the <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> being parsed.</dd><dt>dataLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Length of data in <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> being parsed (i.e., number of cells).</dd><dt>trustHeaderLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if header lengths should be trusted over parsed byte count.</dd><dt>validateCheckSum</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if frame's check-sum should be validated.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_CommandFrameParsingState">CommandFrameParsingState Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />