# Logger.CreatePublisher Method 
 

Looks up the type of the log source

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a> CreatePublisher(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> type,
	<a href="T_GSF_Diagnostics_MessageClass">MessageClass</a> classification
)
```

**VB**<br />
``` VB
Public Shared Function CreatePublisher ( 
	type As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	classification As <a href="T_GSF_Diagnostics_MessageClass">MessageClass</a>
) As <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a>^ CreatePublisher(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ type, 
	<a href="T_GSF_Diagnostics_MessageClass">MessageClass</a> classification
)
```

**F#**<br />
``` F#
static member CreatePublisher : 
        type : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        classification : <a href="T_GSF_Diagnostics_MessageClass">MessageClass</a> -> <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.Logger.CreatePublisher = function(type, classification);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />the type</dd><dt>classification</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageClass">GSF.Diagnostics.MessageClass</a><br />the classification of the type of messages that this publisher will raise.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a><br />\[Missing <returns> documentation for "M:GSF.Diagnostics.Logger.CreatePublisher(System.Type,GSF.Diagnostics.MessageClass)"\]

## See Also


#### Reference
<a href="T_GSF_Diagnostics_Logger">Logger Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />