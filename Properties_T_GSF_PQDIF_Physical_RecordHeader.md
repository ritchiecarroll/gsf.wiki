# RecordHeader Properties
 

The <a href="T_GSF_PQDIF_Physical_RecordHeader">RecordHeader</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_RecordHeader_BodySize">BodySize</a></td><td>
Gets or sets the size of the body, in bytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_RecordHeader_Checksum">Checksum</a></td><td>
Optional checksum (such as a 32-bit CRC) of the record body to verify decompression.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_RecordHeader_HeaderSize">HeaderSize</a></td><td>
Gets or sets the size of the header, in bytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_RecordHeader_NextRecordPosition">NextRecordPosition</a></td><td>
Gets or sets the position of the next record in the PQDIF file. This value is a byte offset relative to the beginning of the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_RecordHeader_Position">Position</a></td><td>
Gets or sets the position of this record.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_RecordHeader_RecordSignature">RecordSignature</a></td><td>
Gets or sets the record's globally unique identifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_RecordHeader_RecordTypeTag">RecordTypeTag</a></td><td>
Gets or sets the tag which identifies the type of the record.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_RecordHeader_Reserved">Reserved</a></td><td>
Reserved to fill structure to 64 bytes. Should be filled with 0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_RecordHeader_TypeOfRecord">TypeOfRecord</a></td><td>
Gets or sets the type of the record which determines the logical structure of the record.</td></tr></table>&nbsp;
<a href="#recordheader-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_RecordHeader">RecordHeader Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />