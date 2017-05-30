# CollectionElement Properties
 

The <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_CollectionElement_Elements">Elements</a></td><td>
Gets a list of the element in this collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_CollectionElement_ReadSize">ReadSize</a></td><td>
Gets or sets the size that the file says the collection is. This may differ from the actual size if, upon parsing the file the end of file is reached before the collection becomes as large as the read size.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_CollectionElement_Size">Size</a></td><td>
Gets or sets the number of elements in the collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_Element_TagOfElement">TagOfElement</a></td><td>
Gets or sets the tag which identifies the element.
 (Inherited from <a href="T_GSF_PQDIF_Physical_Element">Element</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_CollectionElement_TypeOfElement">TypeOfElement</a></td><td>
Gets the type of the element. Returns <a href="T_GSF_PQDIF_Physical_ElementType">Collection</a>.
 (Overrides <a href="P_GSF_PQDIF_Physical_Element_TypeOfElement">Element.TypeOfElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_Element_TypeOfValue">TypeOfValue</a></td><td>
Gets or sets the physical type of the value or values contained by the element.
 (Inherited from <a href="T_GSF_PQDIF_Physical_Element">Element</a>.)</td></tr></table>&nbsp;
<a href="#collectionelement-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />