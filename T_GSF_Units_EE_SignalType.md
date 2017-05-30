# SignalType Enumeration
 

Fundamental signal type enumeration for common EE measurements that represents an explicit type of signal.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum SignalType
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Enumeration SignalType
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum class SignalType
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type SignalType
```

**JavaScript**<br />
``` JavaScript
GSF.Units.EE.SignalType = function();
GSF.Units.EE.SignalType.createEnum('GSF.Units.EE.SignalType', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.IPHM">**IPHM**</td><td>1</td><td>Current phase magnitude.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.IPHA">**IPHA**</td><td>2</td><td>Current phase angle.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.VPHM">**VPHM**</td><td>3</td><td>Voltage phase magnitude.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.VPHA">**VPHA**</td><td>4</td><td>Voltage phase angle.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.FREQ">**FREQ**</td><td>5</td><td>Frequency.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.DFDT">**DFDT**</td><td>6</td><td>Frequency delta (dF/dt).</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.ALOG">**ALOG**</td><td>7</td><td>Analog value.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.FLAG">**FLAG**</td><td>8</td><td>Status flags.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.DIGI">**DIGI**</td><td>9</td><td>Digital values.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.CALC">**CALC**</td><td>10</td><td>Calculated value.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.STAT">**STAT**</td><td>11</td><td>Statistical value.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.ALRM">**ALRM**</td><td>12</td><td>Alarm value.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.QUAL">**QUAL**</td><td>13</td><td>Quality flags.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalType.NONE">**NONE**</td><td>-1</td><td>Undefined signal.</td></tr></table>

## Remarks

This enumeration represents the explicit type of a signal that a value represents.

Contrast this to the <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> enumeration which only defines an abstract type for a signal (e.g., simply a phase or an angle).


## See Also


#### Reference
<a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />