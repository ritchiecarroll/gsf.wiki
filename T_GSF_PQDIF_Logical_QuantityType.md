# QuantityType Class
 

The high-level description of the type of quantity which is being captured by a channel.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PQDIF.Logical.QuantityType<br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class QuantityType
```

**VB**<br />
``` VB
Public NotInheritable Class QuantityType
```

**C++**<br />
``` C++
public ref class QuantityType abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type QuantityType =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.QuantityType = function();

Type.createClass(
	'GSF.PQDIF.Logical.QuantityType');
```

The QuantityType type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PQDIF_Logical_QuantityType_GetInfo">GetInfo</a></td><td>
Gets the information about the quantity type identified by the given ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PQDIF_Logical_QuantityType_IsQuantityTypeID">IsQuantityTypeID</a></td><td>
Determines whether the given ID is a quantity type ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PQDIF_Logical_QuantityType_ToString">ToString</a></td><td>
Gets the name of the quantity type with the given ID.</td></tr></table>&nbsp;
<a href="#quantitytype-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_CPF">CPF</a></td><td>
Probability, value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_Flash">Flash</a></td><td>
Time, latitude, longitude, value, polarity, ellipse.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_Histogram">Histogram</a></td><td>
BinLow, BinHigh, BinID, count.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_Histogram3D">Histogram3D</a></td><td>
XBinLow, XBinHigh, YBinLow, YBinHigh, BinID, count.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_MagDur">MagDur</a></td><td>
Magnitude and duration.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_MagDurCount">MagDurCount</a></td><td>
Time, magnitude, duration, and count.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_MagDurTime">MagDurTime</a></td><td>
Time, magnitude, and duration.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_Phasor">Phasor</a></td><td>
Time-domain measurements including magnitudes and (optionally) phase angle.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_Response">Response</a></td><td>
Frequency-domain measurements including magnitude and (optionally) phase angle.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_ValueLog">ValueLog</a></td><td>
Time-based logged entries.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_WaveForm">WaveForm</a></td><td>
Point-on-wave measurements.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_XY">XY</a></td><td>
X-values and y-values.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityType_XYZ">XYZ</a></td><td>
X-values, y-values, and z-values.</td></tr></table>&nbsp;
<a href="#quantitytype-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />