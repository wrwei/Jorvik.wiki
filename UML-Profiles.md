Default:


The principle of separation of concerns is widely used in engineering, to address the ever growing complexity of system designs. This principle has led to the development of domain specific modelling languages (DSML). Those DSMLs provide constructs that are directly aligned with the concepts of the domain in question. 

The Object Management Group (OMG) is one of the principal international organisations promoting standards supporting the usage of model-based software and systems development. The Unified Modelling Language (UML) standard is the most representative of these and has had definitively significant successes in the software industry as well as in other domains, such as IT and financial systems. UML was designed as a general-purpose modelling language as well as a foundation for deriving different domain-specific languages, mainly through a mechanism called UML profiling.

UML profiling enables the developers to derive domain-specific modelling languages from UML's set of general language concepts. An important advantage of this approach to DSML design is that it allows reuse of existing UML tools and widely available UML expertise (therefore alleviate the integration problem for models defined in different DSML using different technologies). The basic premise of profiles is that all domain specific concepts are derived as extensions or refinements of existing UML concepts, called UML metaclasses. These extensions are called stereotypes. A stereotype definition must be consistent with the abstract syntax and semantics of standard UML meta-classes it extends. Consequently, a profile-based model can be created and manipulated by any tool that supports standard UML. Moreover, because the concepts underlying a profile specialisations of existing UML concepts, users with UML knowledge can adapt to the approach more easily.

A stereotype is defined either as an extension of a UML base metaclass or as a specialization of an existing stereotype. The extension relationship of UML is not an association but a kind of association directed from the stereotype to the extended metaclass. Consequently, the metadata conveyed by the associated the attributes of the stereotype are associated to the extended metaclass in a transparent manner for the metaclass itself. This allows profiles owning the stereotypes to be applied and removed dynamically without modifying the underlying models—a fundamental feature of the profile mechanism.


Read more about UML profile in [1].


Essential: 


[1]. https://www.eclipse.org/papyrus/resources/PapyrusUserGuideSeries_AboutUMLProfile_v1.0.0_d20120606.pdf