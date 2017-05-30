# ArchiveFile.LeadTimeTolerance Property 
 

Gets or sets the number of minutes by which incoming <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> can be ahead of local system clock and still be considered valid.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(15)]
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> LeadTimeTolerance { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(15)>
Public Property LeadTimeTolerance As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(15)]
property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> LeadTimeTolerance {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(15)>]
member LeadTimeTolerance : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_LeadTimeTolerance();
function set_LeadTimeTolerance(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not zero or positive.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />