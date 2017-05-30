# StatementTypes Enumeration
 

Statement types for amendment application.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum StatementTypes
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration StatementTypes
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class StatementTypes
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type StatementTypes
```

**JavaScript**<br />
``` JavaScript
GSF.Data.Model.StatementTypes = function();
GSF.Data.Model.StatementTypes.createEnum('GSF.Data.Model.StatementTypes', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Data.Model.StatementTypes.Select">**Select**</td><td>7</td><td>Apply amendment to all SELECT statements, i.e., SelectCount, SelectSet and SelectRow.</td></tr><tr><td /><td target="F:GSF.Data.Model.StatementTypes.SelectCount">**SelectCount**</td><td>1</td><td>Apply amendment to SELECT COUNT statements.</td></tr><tr><td /><td target="F:GSF.Data.Model.StatementTypes.SelectSet">**SelectSet**</td><td>2</td><td>Apply amendment to SELECT statements that can return multiple rows of data.</td></tr><tr><td /><td target="F:GSF.Data.Model.StatementTypes.SelectRow">**SelectRow**</td><td>4</td><td>Apply amendment to SELECT statements that will return a single row of data.</td></tr><tr><td /><td target="F:GSF.Data.Model.StatementTypes.Insert">**Insert**</td><td>8</td><td>Apply amendment to INSERT statements.</td></tr><tr><td /><td target="F:GSF.Data.Model.StatementTypes.Update">**Update**</td><td>16</td><td>Apply amendment to UPDATE statements.</td></tr><tr><td /><td target="F:GSF.Data.Model.StatementTypes.Delete">**Delete**</td><td>32</td><td>Apply amendment to DELETE statements.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />