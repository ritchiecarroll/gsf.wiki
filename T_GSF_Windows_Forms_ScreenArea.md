# ScreenArea Class
 

Returns screen area statistics and capture functionality for all connected screens.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Windows.Forms.ScreenArea<br />
**Namespace:**&nbsp;<a href="N_GSF_Windows_Forms">GSF.Windows.Forms</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class ScreenArea
```

**VB**<br />
``` VB
Public NotInheritable Class ScreenArea
```

**C++**<br />
``` C++
public ref class ScreenArea abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type ScreenArea =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Windows.Forms.ScreenArea = function();

Type.createClass(
	'GSF.Windows.Forms.ScreenArea');
```

The ScreenArea type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Windows_Forms_ScreenArea_BottomMostBound">BottomMostBound</a></td><td>
Gets the greatest "y" coordinate of all screens on the system</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Windows_Forms_ScreenArea_LeftMostBound">LeftMostBound</a></td><td>
Gets the least "x" coordinate of all screens on the system</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Windows_Forms_ScreenArea_MaximumHeight">MaximumHeight</a></td><td>
Gets the height of the screen with the highest resolution.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Windows_Forms_ScreenArea_MaximumWidth">MaximumWidth</a></td><td>
Gets the width of the screen with the highest resolution.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Windows_Forms_ScreenArea_MinimumHeight">MinimumHeight</a></td><td>
Gets the height of the screen with the lowest resolution.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Windows_Forms_ScreenArea_MinimumWidth">MinimumWidth</a></td><td>
Gets the width of the screen with the lowest resolution.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Windows_Forms_ScreenArea_RightMostBound">RightMostBound</a></td><td>
Gets the greatest "x" coordinate of all screens on the system</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Windows_Forms_ScreenArea_TopMostBound">TopMostBound</a></td><td>
Gets the least "y" coordinate of all screens on the system</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Windows_Forms_ScreenArea_TotalHeight">TotalHeight</a></td><td>
Gets the total height of all the screens relative to their arrangement.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Windows_Forms_ScreenArea_TotalWidth">TotalWidth</a></td><td>
Gets the total width of all the screens relative to their arrangement.</td></tr></table>&nbsp;
<a href="#screenarea-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Windows_Forms_ScreenArea_Capture">Capture()</a></td><td>
Performs screen capture over all monitors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Windows_Forms_ScreenArea_Capture_1">Capture(ImageFormat)</a></td><td>
Performs screen capture over all monitors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Windows_Forms_ScreenArea_Capture_2">Capture(Rectangle)</a></td><td>
Performs a screen capture the given <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Windows_Forms_ScreenArea_Capture_4">Capture(Screen)</a></td><td>
Performs screen capture for given <a href="http://msdn2.microsoft.com/en-us/library/e8xzhd15" target="_blank">Screen</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Windows_Forms_ScreenArea_Capture_3">Capture(Rectangle, ImageFormat)</a></td><td>
Performs a screen capture the given <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> and <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Windows_Forms_ScreenArea_Capture_5">Capture(Screen, ImageFormat)</a></td><td>
Performs screen capture for given <a href="http://msdn2.microsoft.com/en-us/library/e8xzhd15" target="_blank">Screen</a> and <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a>.</td></tr></table>&nbsp;
<a href="#screenarea-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Windows_Forms">GSF.Windows.Forms Namespace</a><br />