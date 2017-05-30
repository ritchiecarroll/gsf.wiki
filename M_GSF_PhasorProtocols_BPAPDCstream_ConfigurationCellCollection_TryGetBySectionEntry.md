# ConfigurationCellCollection.TryGetBySectionEntry Method 
 

Attempts to retrieve a <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a> from this <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCellCollection">ConfigurationCellCollection</a> with the specified *sectionEntry*.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetBySectionEntry(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sectionEntry,
	ref <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a> configurationCell
)
```

**VB**<br />
``` VB
Public Function TryGetBySectionEntry ( 
	sectionEntry As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ByRef configurationCell As <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetBySectionEntry(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sectionEntry, 
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a>^% configurationCell
)
```

**F#**<br />
``` F#
member TryGetBySectionEntry : 
        sectionEntry : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        configurationCell : <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryGetBySectionEntry(sectionEntry, configurationCell);
```


#### Parameters
&nbsp;<dl><dt>sectionEntry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="P_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell_SectionEntry">SectionEntry</a> value to try to find.</dd><dt>configurationCell</dt><dd>Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">GSF.PhasorProtocols.BPAPDCstream.ConfigurationCell</a><br /><a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a> with the specified *sectionEntry* if found; otherwise `null`.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a> with the specified *sectionEntry* is found; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCellCollection">ConfigurationCellCollection Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />