# ServerCommand Enumeration
 

Server commands received by <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a> and sent by <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum ServerCommand
```

**VB**<br />
``` VB
Public Enumeration ServerCommand
```

**C++**<br />
``` C++
public enum class ServerCommand
```

**F#**<br />
``` F#
type ServerCommand
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.ServerCommand = function();
GSF.TimeSeries.Transport.ServerCommand.createEnum('GSF.TimeSeries.Transport.ServerCommand', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.Authenticate">**Authenticate**</td><td>0</td><td>Authenticate command.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.MetaDataRefresh">**MetaDataRefresh**</td><td>1</td><td>Meta data refresh command.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.Subscribe">**Subscribe**</td><td>2</td><td>Subscribe command.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.Unsubscribe">**Unsubscribe**</td><td>3</td><td>Unsubscribe command.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.RotateCipherKeys">**RotateCipherKeys**</td><td>4</td><td>Rotate cipher keys.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UpdateProcessingInterval">**UpdateProcessingInterval**</td><td>5</td><td>Update processing interval.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.DefineOperationalModes">**DefineOperationalModes**</td><td>6</td><td>Define operational modes for subscriber connection.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.ConfirmNotification">**ConfirmNotification**</td><td>7</td><td>Confirm receipt of a notification.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.ConfirmBufferBlock">**ConfirmBufferBlock**</td><td>8</td><td>Confirm receipt of a buffer block measurement.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.PublishCommandMeasurements">**PublishCommandMeasurements**</td><td>9</td><td>Provides measurements to the publisher over the command channel.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand00">**UserCommand00**</td><td>208</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand01">**UserCommand01**</td><td>209</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand02">**UserCommand02**</td><td>210</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand03">**UserCommand03**</td><td>211</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand04">**UserCommand04**</td><td>212</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand05">**UserCommand05**</td><td>213</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand06">**UserCommand06**</td><td>214</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand07">**UserCommand07**</td><td>215</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand08">**UserCommand08**</td><td>216</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand09">**UserCommand09**</td><td>217</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand10">**UserCommand10**</td><td>218</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand11">**UserCommand11**</td><td>219</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand12">**UserCommand12**</td><td>220</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand13">**UserCommand13**</td><td>221</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand14">**UserCommand14**</td><td>222</td><td>Code for handling user-defined commands.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.ServerCommand.UserCommand15">**UserCommand15**</td><td>223</td><td>Code for handling user-defined commands.</td></tr></table>

## Remarks
Solicited server commands will receive a <a href="T_GSF_TimeSeries_Transport_ServerResponse">Succeeded</a> or <a href="T_GSF_TimeSeries_Transport_ServerResponse">Failed</a> response code along with an associated success or failure message. Message type for successful responses will be based on server command - for example, server response for a successful MetaDataRefresh command will return a serialized <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> of the available server metadata. Message type for failed responses will always be a string of text representing the error message.

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />