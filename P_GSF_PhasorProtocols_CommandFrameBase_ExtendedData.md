# CommandFrameBase.ExtendedData Property 
 

Gets or sets extended binary image data for this <a href="T_GSF_PhasorProtocols_CommandFrameBase">CommandFrameBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] ExtendedData { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property ExtendedData As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ ExtendedData {
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ get ();
	void set (array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ value);
}
```

**F#**<br />
``` F#
abstract ExtendedData : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] with get, set
override ExtendedData : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ExtendedData();
function set_ExtendedData(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]

#### Implements
<a href="P_GSF_PhasorProtocols_ICommandFrame_ExtendedData">ICommandFrame.ExtendedData</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_CommandFrameBase">CommandFrameBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />