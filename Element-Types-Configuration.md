Default:

The Element Types Configuration is Papyrus' extension on GMF's Element Types Configuration Framework. It establishes the links between the Stereotypes defined in the UML profile, and 1) the UML metaclass that the Stereotype extends and 2) the concrete syntax for the UML metaclass that the Stereotype extends.

In this sense, the element types configuration can be used to identify what graphical notation kind to be used whilst creating UML Stereotypes in the UML Profile editor.

Essential: 

Basically an ElementTypesConfiguration model defines, for each element defined in the UML profile:

1. A specialisation type, which specifies the abstract syntax in UML it extends (specialises);
1. A specialisation type, which specifies the concrete syntax in UML it extends (specialises);
1. An Apply Stereotype Advice Configuration, which establishes the link between the element defined in the UML profile and the specialisation type defined in 1).

For the 

