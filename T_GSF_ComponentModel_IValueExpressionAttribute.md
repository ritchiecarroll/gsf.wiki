# IValueExpressionAttribute Interface
 

Defines an interface for value expression attributes.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IValueExpressionAttribute
```

**VB**<br />
``` VB
Public Interface IValueExpressionAttribute
```

**C++**<br />
``` C++
public interface class IValueExpressionAttribute
```

**F#**<br />
``` F#
type IValueExpressionAttribute =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.IValueExpressionAttribute = function();
GSF.ComponentModel.IValueExpressionAttribute.createInterface('GSF.ComponentModel.IValueExpressionAttribute');
```

The IValueExpressionAttribute type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComponentModel_IValueExpressionAttribute_Cached">Cached</a></td><td>
Gets or sets value that determines if value should be cached after first evaluation. Defaults to `false`.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComponentModel_IValueExpressionAttribute_EvaluationOrder">EvaluationOrder</a></td><td>
Gets or sets the numeric evaluation order for this expression. Defaults to zero.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComponentModel_IValueExpressionAttribute_Expression">Expression</a></td><td>
Gets C# expression that will evaluate to the desired value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComponentModel_IValueExpressionAttribute_TypeRegistry">TypeRegistry</a></td><td>
Gets or sets any TypeRegistry to use if the attribute <a href="P_GSF_ComponentModel_IValueExpressionAttribute_Expression">Expression</a> needs to be pre-parsed.</td></tr></table>&nbsp;
<a href="#ivalueexpressionattribute-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComponentModel_IValueExpressionAttribute_GetExpressionUpdateValue">GetExpressionUpdateValue</a></td><td>
Gets the modeled property based value used to update the <a href="P_GSF_ComponentModel_IValueExpressionAttribute_Expression">Expression</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComponentModel_IValueExpressionAttribute_GetPropertyUpdateValue">GetPropertyUpdateValue</a></td><td>
Gets the <a href="P_GSF_ComponentModel_IValueExpressionAttribute_Expression">Expression</a> based value used to update a modeled property.</td></tr></table>&nbsp;
<a href="#ivalueexpressionattribute-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />