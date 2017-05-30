# SignalKind Enumeration
 

Fundamental signal type enumeration for common EE measurements that represents a kind of signal, not an explicit type.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum SignalKind
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Enumeration SignalKind
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum class SignalKind
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type SignalKind
```

**JavaScript**<br />
``` JavaScript
GSF.Units.EE.SignalKind = function();
GSF.Units.EE.SignalKind.createEnum('GSF.Units.EE.SignalKind', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.Angle">**Angle**</td><td>0</td><td>Phase angle.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.Magnitude">**Magnitude**</td><td>1</td><td>Phase magnitude.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.Frequency">**Frequency**</td><td>2</td><td>Line frequency.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.DfDt">**DfDt**</td><td>3</td><td>Frequency delta over time (dF/dt).</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.Status">**Status**</td><td>4</td><td>Status flags.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.Digital">**Digital**</td><td>5</td><td>Digital value.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.Analog">**Analog**</td><td>6</td><td>Analog value.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.Calculation">**Calculation**</td><td>7</td><td>Calculated value.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.Statistic">**Statistic**</td><td>8</td><td>Statistical value.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.Alarm">**Alarm**</td><td>9</td><td>Alarm value.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.Quality">**Quality**</td><td>10</td><td>Quality flags.</td></tr><tr><td /><td target="F:GSF.Units.EE.SignalKind.Unknown">**Unknown**</td><td>11</td><td>Undetermined signal type.</td></tr></table>

## Remarks

This enumeration represents the basic type of a signal used to suffix a formatted signal reference. When used in context along with an optional index the fundamental signal type will identify a signal's location within a frame of data (see <a href="T_GSF_Units_EE_SignalReference">SignalReference</a>).

Contrast this to the <a href="T_GSF_Units_EE_SignalType">SignalType</a> enumeration which further defines an explicit type for a signal (e.g., a voltage or current type for an angle).


## See Also


#### Reference
<a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />