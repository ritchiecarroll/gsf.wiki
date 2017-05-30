# ConfigurationFrame.ChecksumIsValid Method 
 

Determines if checksum in the *buffer* is valid.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ChecksumIsValid(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
)
```

**VB**<br />
``` VB
Protected Overrides Function ChecksumIsValid ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ChecksumIsValid(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
) override
```

**F#**<br />
``` F#
abstract ChecksumIsValid : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override ChecksumIsValid : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function ChecksumIsValid(buffer, startIndex);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer image to validate.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index into *buffer* to perform checksum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Flag that determines if checksum over *buffer* is valid.

## Remarks
SEL Fast Message doesn't define a binary configuration frame - so no checksum is defined - this always returns true.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame Class</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />