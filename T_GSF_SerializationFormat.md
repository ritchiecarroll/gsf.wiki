# SerializationFormat Enumeration
 

Indicates the format of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> serialization or deserialization.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum SerializationFormat
```

**VB**<br />
``` VB
Public Enumeration SerializationFormat
```

**C++**<br />
``` C++
public enum class SerializationFormat
```

**F#**<br />
``` F#
type SerializationFormat
```

**JavaScript**<br />
``` JavaScript
GSF.SerializationFormat = function();
GSF.SerializationFormat.createEnum('GSF.SerializationFormat', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.SerializationFormat.Xml">**Xml**</td><td>0</td><td><a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is serialized or deserialized using <a href="http://msdn2.microsoft.com/en-us/library/ms405768" target="_blank">DataContractSerializer</a> to XML (eXtensible Markup Language) format.</td></tr><tr><td /><td target="F:GSF.SerializationFormat.Json">**Json**</td><td>1</td><td><a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is serialized or deserialized using <a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">DataContractJsonSerializer</a> to JSON (JavaScript Object Notation) format.</td></tr><tr><td /><td target="F:GSF.SerializationFormat.Binary">**Binary**</td><td>2</td><td><a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is serialized or deserialized using <a href="http://msdn2.microsoft.com/en-us/library/y50tb888" target="_blank">BinaryFormatter</a> to binary format.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />