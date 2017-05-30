# Damping Class
 

Defines a few damping functions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Media.Music.Damping<br />
**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Damping
```

**VB**<br />
``` VB
Public NotInheritable Class Damping
```

**C++**<br />
``` C++
public ref class Damping abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Damping =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.Damping = function();

Type.createClass(
	'GSF.Media.Music.Damping');
```

The Damping type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Damping_InverseLogarithmic">InverseLogarithmic</a></td><td>
Produces an inverse logarithmic damping curve - slowly damping with a sharp end from 1 to 0 over the *samplePeriod*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Damping_Linear">Linear</a></td><td>
Produces a linear damping curve - damping with a perfect slope from 1 to 0 over the *samplePeriod*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Damping_Logarithmic">Logarithmic</a></td><td>
Produces a logarithmic damping curve - strong at first and damping quickly over time from 1 to 0 over the *samplePeriod*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Damping_Natural">Natural</a></td><td>
Produces a natural damping curve very similar to that of a string based instrument - strong at first and damping quickly over time from 1 to 0 over the *samplePeriod*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Damping_ReverseLinear">ReverseLinear</a></td><td>
Produces a reverse linear damping curve - damping with a perfect slope from 0 to 1 over the *samplePeriod*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Damping_Sinusoidal">Sinusoidal</a></td><td>
Produces a sinusoidal damping curve oscillating from 1 to 0 to 1 over the *samplePeriod*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Music_Damping_Zero">Zero</a></td><td>
Produces a damping signature that represents no damping over time.</td></tr></table>&nbsp;
<a href="#damping-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />