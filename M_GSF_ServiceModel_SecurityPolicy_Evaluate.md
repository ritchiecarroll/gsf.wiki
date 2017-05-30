# SecurityPolicy.Evaluate Method 
 

Evaluates the *evaluationContext* and initializes security.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Evaluate(
	<a href="http://msdn2.microsoft.com/en-us/library/ms583242" target="_blank">EvaluationContext</a> evaluationContext,
	ref <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> state
)
```

**VB**<br />
``` VB
Public Overridable Function Evaluate ( 
	evaluationContext As <a href="http://msdn2.microsoft.com/en-us/library/ms583242" target="_blank">EvaluationContext</a>,
	ByRef state As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Evaluate(
	<a href="http://msdn2.microsoft.com/en-us/library/ms583242" target="_blank">EvaluationContext</a>^ evaluationContext, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^% state
)
```

**F#**<br />
``` F#
abstract Evaluate : 
        evaluationContext : <a href="http://msdn2.microsoft.com/en-us/library/ms583242" target="_blank">EvaluationContext</a> * 
        state : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Evaluate : 
        evaluationContext : <a href="http://msdn2.microsoft.com/en-us/library/ms583242" target="_blank">EvaluationContext</a> * 
        state : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Evaluate(evaluationContext, state);
```


#### Parameters
&nbsp;<dl><dt>evaluationContext</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms583242" target="_blank">System.IdentityModel.Policy.EvaluationContext</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/ms583242" target="_blank">EvaluationContext</a> object.</dd><dt>state</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Custom state of the <a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.ServiceModel.SecurityPolicy.Evaluate(System.IdentityModel.Policy.EvaluationContext,System.Object@)"\]

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms569618" target="_blank">IAuthorizationPolicy.Evaluate(EvaluationContext, Object)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy Class</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />