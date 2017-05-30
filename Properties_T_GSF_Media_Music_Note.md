# Note Properties
 

The <a href="T_GSF_Media_Music_Note">Note</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Damping">Damping</a></td><td>
Gets or sets the individual damping function used to lower the sound volume for this note over time. If this damping function is not defined, the damping algorithm of the song will be used for the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Dots">Dots</a></td><td>
Gets or sets the total dotted note length extensions that apply to this note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Dynamic">Dynamic</a></td><td>
Gets or sets the dynamic (i.e., volume) expressed as percentage in the range of 0 to 1 for this note. If the dynamic is set to -1, the dynamic of the song will be used.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_EndTimeIndex">EndTimeIndex</a></td><td>
Gets or sets end time index for this note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Frequency">Frequency</a></td><td>
Gets or sets frequency of this note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_ID">ID</a></td><td>
Gets or sets note ID of the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_NamedDynamic">NamedDynamic</a></td><td>
Gets or sets the named dynamic (i.e., volume) for this note. If the dynamic is undefined, the dynamic of the song will be used.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_NamedValue">NamedValue</a></td><td>
Get or sets the note value, expressed in American form, representing the length of the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_NamedValueBritish">NamedValueBritish</a></td><td>
Get or sets the note value, expressed in British form, representing the length of the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_SamplePeriod">SamplePeriod</a></td><td>
Gets or sets the sample period for this note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_StartTimeIndex">StartTimeIndex</a></td><td>
Gets or sets start time index for this note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Timbre">Timbre</a></td><td>
Gets or sets the individual tibre function used to synthesize the sounds for this note (i.e., the instrument). If this timbre function is not defined, the timbre of the song will be used for the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_Value">Value</a></td><td>
Get or sets the relative note value representing the length of the note.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_Music_Note_ValueTime">ValueTime</a></td><td>
Gets the cached note value time, in seconds, calculated from a call to <a href="M_GSF_Media_Music_Note_CalculateValueTime">CalculateValueTime(Tempo)</a>.</td></tr></table>&nbsp;
<a href="#note-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Media_Music_Note">Note Class</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />