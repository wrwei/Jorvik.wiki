## Default:
A bit background, you can safely skip if you consider yourself a modelling expert:  
> The principle of separation of concerns is widely used in engineering, to address the ever growing complexity of system designs. This principle has led to the development of domain specific modelling languages (DSML). Those DSMLs provide constructs that are directly aligned with the concepts of the domain in question. 

> The Object Management Group (OMG) is one of the principal international organisations promoting standards supporting the usage of model-based software and systems development. The Unified Modelling Language (UML) standard is the most representative of these and has had definitively significant successes in the software industry as well as in other domains, such as IT and financial systems. UML was designed as a general-purpose modelling language as well as a foundation for deriving different domain-specific languages, mainly through a mechanism called UML profiling.

> UML profiling enables the developers to derive domain-specific modelling languages from UML's set of general language concepts. An important advantage of this approach to DSML design is that it allows reuse of existing UML tools and widely available UML expertise (therefore alleviate the integration problem for models defined in different DSML using different technologies). The basic premise of profiles is that all domain specific concepts are derived as extensions or refinements of existing UML concepts, called UML metaclasses. These extensions are called stereotypes. A stereotype definition must be consistent with the abstract syntax and semantics of standard UML meta-classes it extends. Consequently, a profile-based model can be created and manipulated by any tool that supports standard UML. Moreover, because the concepts underlying a profile specialisations of existing UML concepts, users with UML knowledge can adapt to the approach more easily.

> A stereotype is defined either as an extension of a UML base metaclass or as a specialization of an existing stereotype. The extension relationship of UML is not an association but a kind of association directed from the stereotype to the extended metaclass. Consequently, the metadata conveyed by the associated the attributes of the stereotype are associated to the extended metaclass in a transparent manner for the metaclass itself. This allows profiles owning the stereotypes to be applied and removed dynamically without modifying the underlying models—a fundamental feature of the profile mechanism.

Read more about UML profile in [1].

The participants of the experiment are asked to create a UML profile for the Webpage metamodel mentioned in [2]. For convenience, the metamodel is provided in [3]. 

In order to create an UML profile for the Webpage metamode, the participants need to

1). Identify the Nodes and Edges in the metamodel;  
2). Import the corresponding meta-classes from the UML metamodel (e.g. Class for nodes and Association for edges);  
3). Create corresponding Stereotypes;  
4). Link the Stereotypes with the meta-classes they extend using the "Extension" edge in the palette  
5). Define OCL constraints for the edges, which are a) checkEndTypes - to check that the objects connected by the edge are of correct types; and b) checkNavigability - check that the direction of the reference for the edge is correct  
6). Define the UML profile, give the profile a name and URI and save it so that Papyrus defines this version of the profile in its registry.

**Note: This process takes about 60 minutes for experienced users and may take up to >120 minutes for inexperienced users.**


## Essential: 

To create the Webpage UML Profile:  
1). Metamodel elements Web, Webpage, Category and Article can be identified as extensions of UML::Class, whereas references: +pages (of Web), +article (of Category) and +category (of Webpage) can be identified as extensions of UML::Associations.  
2). Therefore, import the Class meta-class and the Association meta-class in your profile diagram.  
3). Create Stereotypes and name them Web, Webpage, Category and Article using the "Stereotype" creation tool in the palette, then create associations among these elements in accordance to the references defined in the ecore metamodel. Then, use the "Extension" connection tool from the palette to link these Stereotypes to the Class meta-class you imported in step 2).   
4). Create Stereotypes pages, article and category (in lower cases) using the "Stereotype" creation tool in the palette, then use the "Extension" connection tool from the palette to link these Stereotypes to the Association meta-class you imported in step 2).  
5). You'll have to define your own OCL constraints, but here's an example for you to use as an example, for the 'pages' reference;  

**checkEndTypes:**  
`let source = self.base_Association.endType->selectByKind(UML::Class), target = self.base_Association.endType->selectByKind(UML::Class) in source->exists(c|c.extension_Web->notEmpty()) and target->exists(c|c.extension_Webpage -> notEmpty())`  

**checkNavigability:**  
`let memberEnds = self.base_Association.memberEnd in let WebpageEnd = memberEnds->select(type.oclIsKindOf(UML::Class) and type.oclAsType(UML::Class).extension_Web->notEmpty()), WebEnd = memberEnds->select(type.oclIsKindOf(UML::Class) and type.oclAsType(UML::Class).extension_Webpage->notEmpty())in if WebEnd->notEmpty() and WebpageEnd->notEmpty() then WebEnd->first().isNavigable() = true and WebpageEnd->first().isNavigable() = false else false endif`

The created UML profile should look like the picture shown below (OCL constraints are not shown):  
![The completed profile](https://github.com/wrwei/Jorvik/blob/master/example.website/screenshot/profile.png)


## Reference:

[[1]](https://www.eclipse.org/papyrus/resources/PapyrusUserGuideSeries_AboutUMLProfile_v1.0.0_d20120606.pdf)  
[[2]](https://www.vogella.com/tutorials/EclipseEMF/article.html)  
[[3]](https://github.com/wrwei/Jorvik/tree/master/example.website/model)