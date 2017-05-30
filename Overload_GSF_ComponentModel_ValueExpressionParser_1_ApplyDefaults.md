# ValueExpressionParser(*T*).ApplyDefaults Method 
 


## Overload List
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComponentModel_ValueExpressionParser_1_ApplyDefaults">ApplyDefaults(IEnumerable(PropertyInfo), TypeRegistry)</a></td><td>
Generates a delegate that will update an instance of type *T* applying any specified <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> or <a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a> instances that are declared on the type *T* properties. Target *T* instance is accepted as the parameter to the returned delegate <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComponentModel_ValueExpressionParser_1_ApplyDefaults__1">ApplyDefaults(TExpressionScope)(IEnumerable(PropertyInfo), TypeRegistry)</a></td><td>
Generates a delegate that will update an instance of type *T* accepting a contextual <a href="T_GSF_ComponentModel_IValueExpressionScope_1">IValueExpressionScope(T)</a> object parameter applying any specified <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> or <a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a> instances that are declared on the type *T* properties. Target *T* instance needs to be assigned to the <a href="P_GSF_ComponentModel_IValueExpressionScope_1_Instance">Instance</a> property prior to call.</td></tr></table>&nbsp;
<a href="#valueexpressionparser(*t*).applydefaults-method">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser(T) Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />