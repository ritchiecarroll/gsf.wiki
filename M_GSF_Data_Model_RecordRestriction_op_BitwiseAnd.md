# RecordRestriction.BitwiseAnd Operator 
 

Combines two record restrictions with an AND condition.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> operator &(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> left,
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> right
)
```

**VB**<br />
``` VB
Public Shared Operator And ( 
	left As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>,
	right As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>
) As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ operator &(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ left, 
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ right
)
```

**F#**<br />
``` F#
static let inline (&&&)
        left : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> * 
        right : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>  : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>
```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_GSF_Data_Model_RecordRestriction">GSF.Data.Model.RecordRestriction</a><br /><a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> left operand.</dd><dt>right</dt><dd>Type: <a href="T_GSF_Data_Model_RecordRestriction">GSF.Data.Model.RecordRestriction</a><br /><a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> right operand.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a><br />New combined record restriction.

## Remarks
If both parameters are `null`, result will be `null`. If one parameter is `null` and the other parameter is not, the non-null parameter will be returned. Equally, if the <a href="F_GSF_Data_Model_RecordRestriction_FilterExpression">FilterExpression</a> of both parameters are `null`, empty or only whitespace, then the result will be `null`. If one parameter has a filter expression that is `null`, empty or whitespace and the other parameter's filter expression is defined, then the parameter that has a filter expression will be returned.

## See Also


#### Reference
<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />