# RadiusPacket.GetAttributeValue Method 
 

Gets the value of the specified *attributeType* if it is present in the <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>.

**Namespace:**&nbsp;<a href="N_GSF_Communication_Radius">GSF.Communication.Radius</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] GetAttributeValue(
	<a href="T_GSF_Communication_Radius_AttributeType">AttributeType</a> attributeType
)
```

**VB**<br />
``` VB
Public Function GetAttributeValue ( 
	attributeType As <a href="T_GSF_Communication_Radius_AttributeType">AttributeType</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ GetAttributeValue(
	<a href="T_GSF_Communication_Radius_AttributeType">AttributeType</a> attributeType
)
```

**F#**<br />
``` F#
member GetAttributeValue : 
        attributeType : <a href="T_GSF_Communication_Radius_AttributeType">AttributeType</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 

```

**JavaScript**<br />
``` JavaScript
function GetAttributeValue(attributeType);
```


#### Parameters
&nbsp;<dl><dt>attributeType</dt><dd>Type: <a href="T_GSF_Communication_Radius_AttributeType">GSF.Communication.Radius.AttributeType</a><br /><a href="P_GSF_Communication_Radius_RadiusPacketAttribute_Type">Type</a> of the <a href="T_GSF_Communication_Radius_RadiusPacketAttribute">RadiusPacketAttribute</a> whose value is to be retrieved.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br /><a href="T_GSF_Communication_Radius_RadiusPacketAttribute">RadiusPacketAttribute</a>.<a href="P_GSF_Communication_Radius_RadiusPacketAttribute_Value">Value</a> if <a href="T_GSF_Communication_Radius_RadiusPacketAttribute">RadiusPacketAttribute</a> is present; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket Class</a><br /><a href="N_GSF_Communication_Radius">GSF.Communication.Radius Namespace</a><br />