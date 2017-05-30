# AdapterFileFormat Enumeration
 

Specifies the file format of the adapters to be loaded by the <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum AdapterFileFormat
```

**VB**<br />
``` VB
Public Enumeration AdapterFileFormat
```

**C++**<br />
``` C++
public enum class AdapterFileFormat
```

**F#**<br />
``` F#
type AdapterFileFormat
```

**JavaScript**<br />
``` JavaScript
GSF.Adapters.AdapterFileFormat = function();
GSF.Adapters.AdapterFileFormat.createEnum('GSF.Adapters.AdapterFileFormat', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Adapters.AdapterFileFormat.Assembly">**Assembly**</td><td>0</td><td>Adapters are <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>s inside Assembly files (DLLs).</td></tr><tr><td /><td target="F:GSF.Adapters.AdapterFileFormat.SerializedBin">**SerializedBin**</td><td>1</td><td>Adapters are binary serialized instances persisted to files.</td></tr><tr><td /><td target="F:GSF.Adapters.AdapterFileFormat.SerializedXml">**SerializedXml**</td><td>2</td><td>Adapters are XML serialized instances persisted to files.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />