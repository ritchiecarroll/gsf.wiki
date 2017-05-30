# IniFileNameEditor.InitializeDialog Method 
 

Initializes the open file dialog when it is created.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void InitializeDialog(
	<a href="http://msdn2.microsoft.com/en-us/library/y1kh29w3" target="_blank">OpenFileDialog</a> openFileDialog
)
```

**VB**<br />
``` VB
Protected Overrides Sub InitializeDialog ( 
	openFileDialog As <a href="http://msdn2.microsoft.com/en-us/library/y1kh29w3" target="_blank">OpenFileDialog</a>
)
```

**C++**<br />
``` C++
protected:
virtual void InitializeDialog(
	<a href="http://msdn2.microsoft.com/en-us/library/y1kh29w3" target="_blank">OpenFileDialog</a>^ openFileDialog
) override
```

**F#**<br />
``` F#
abstract InitializeDialog : 
        openFileDialog : <a href="http://msdn2.microsoft.com/en-us/library/y1kh29w3" target="_blank">OpenFileDialog</a> -> unit 
override InitializeDialog : 
        openFileDialog : <a href="http://msdn2.microsoft.com/en-us/library/y1kh29w3" target="_blank">OpenFileDialog</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function InitializeDialog(openFileDialog);
```


#### Parameters
&nbsp;<dl><dt>openFileDialog</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/y1kh29w3" target="_blank">System.Windows.Forms.OpenFileDialog</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/y1kh29w3" target="_blank">OpenFileDialog</a> to use to select a file name.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_IniFileNameEditor">IniFileNameEditor Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />