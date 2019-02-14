## Default:

The Element Types Configuration is Papyrus' extension on GMF's Element Types Configuration Framework. It establishes the links between the Stereotypes defined in the UML profile, and 1) the UML metaclass that the Stereotype extends and 2) the concrete syntax for the UML metaclass that the Stereotype extends.

In this sense, the element types configuration can be used to identify what graphical notation kind to be used whilst creating UML Stereotypes in the UML Profile editor.

Basically an ElementTypesConfiguration model defines, for each element defined in the UML profile:

1. A specialisation type, which specifies the abstract syntax in UML it extends (specialises);  
2. A specialisation type, which specifies the concrete syntax in UML it extends (specialises);  
3. An Apply Stereotype Advice Configuration, which establishes the link between the element defined in the UML profile and the specialisation type defined in 1).  

The ElementTypesConfiguration model conforms to the ElementTypesConfiguration metamodel, which is defined in the Papyrus plug-in org.eclipse.papyrus.infra.types.

**Note: this task should take 90 mins for experience modelers, and can take up to >180 minutes for inexperienced modelers**

## Essential: 

For the Webpage, you are required to create the ElementTypesConfiguration, there is a generation facility provided by Papyrus but it generates imcomplete models (due to the migration problem caused by Oxygen). 

Thus, you are required to do the following:  
1. Create a SpecialisationTypeConfiguration for each of the Stereotypes you defined in your UML profile. For the features: 
* Hint: UML::Class or UML::Association depending on your Stereotype
* Identifier: give it a meaningful identifier
* Kind: org.eclipse.gmf.runtime.emf.type.core.IHintedType
* Name: give it a meaningful name
* Specialised Types: For Class you should look for the UML::Class, which is a MetamodelTypeConfiguration; For Association
you should look for the UML::AssociationBase, which is also a MetamodelTypeConfiguration.
2. Create a StereotypeApplicationMatcher for the SpecialisationTypeConfiguration you created in Step 1). For the features:
* Profile URI: You should use the uri you defined in your UML profile
* Stereotypes Qualified Names: You should follow the form: "ProfileName::StereotypeName", for example, if you name your profile "website", then for the "Web" Stereotype, the qualified name should be **website::Web**  
3. Create another SpecialisationTypeConfiguration - this is how you specify what shape your Stereotype should follow. For the features:
* Hint: Class_Shape or Association_Shape depending on your stereotype
* Identifier: give it a meaningful identifier
* Kind: org.eclipse.gmf.runtime.emf.type.core.IHintedType
* Name: give it a meaningful name
* Specialised Types: For Class you should look for the "Class Shape", which is a SpecialisationTypeConfiguration; For Association you should look for the "Association Shape". Note: you should also include the SpecialisationTypeConfiguration you created in step 1) in the list.
4. For each Stereotype, you should create an ApplyStereotypeAdviceConfiguration, its features:
* Identifier: give it a meaningful identifier
* Inheritance: none
* Target: look for the SpecialisationTypeConfiguration you created in Step 1.
5. Create a StereotypeToApply in your ApplyStereotypeAdviceConfiguration in Step 4), its features:
* Required Profiles: provide the name of your profile
* Stereotype Qualified Name, please refer to step 2)
* Update Name: true

You are done!

