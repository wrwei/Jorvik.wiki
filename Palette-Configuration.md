## Default:

A palette configuration enables the users of Papyrus to define the creation tools and the edge tools for their UML profile editors. There are two types of tools: 1) Creation Tools, which are used to create Nodes in the diagram; 2) Connection Tools, which are used to create edges that connect Nodes in the diagram.  
The users are also able to create "drawers" in the palette, which they can group their creation tool in their preferences.  

Thus, for each of the Stereotypes defined in your profile, create its corresponding creation tool (Creation Tool/Edge Tool), its features;
* Name: give it a name
* Identifier: give it an id
* Kind: select the correct kind
* Icon: provide the location of the icon for this tool
* Element types: you should refer to your SpecialisationTypeConfiguration you defined in your ElementTypesConfiguration model.

**Note: this task should take 20 mins for experience modelers, and can take up to >60 minutes for inexperienced modelers**

## Essential: 

The most difficult part is to refer to the SpecialisationTypeConfiguration in your ElementTypesConfiguration model, since there is no way to register the Element Types Configuration model to Papyrus (when I say no way, I meant it does not work), you are required to populate the reference by your very self. To do that, open the palette configuration using text editor, and under the
-elementDescriptors- tag, add:  
` <elementType xmi:type="elementtypesconfigurations:SpecializationTypeConfiguration" href="diagramshapes.elementtypesconfigurations#_O9VNozCBEemejazLoa-CDw"/>
`  
Note: remember in the code above "_O9VNozCBEemejazLoa-CDw" is the XMI id I have in my own ElementTypesConfiguration model, you need to find out the XMI id for your SpecialisationTypeConfiguration in your ElementTypesConfiguration model.   

Enjoy! 😃 

You are done!



