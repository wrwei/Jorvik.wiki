## Default:
Since Oxygen, Papyrus introduced the notion of the Architecture model, using which the users are able to define the architecture of their domains, as well as concerns, stakeholders, description languages, viewpoints, etc. Through the Architecture model, the users are able to reference to their uml profiles,  element types configuration models, palette configuration models, as well as their CSS custom styles uniformly to specify the architecture of their UML profile editors.  

For the Webpage profile, you need to:

1. Model your concern
2. Model your stakeholders
3. Model your description language, where you need to:
* reference to your element types configuration model
* reference to your diagram creation class (new to papyrus)
* reference to the UML metamodel
* populate its corresponding attributes
4. Model your Viewpoint under your description Language
5. Model your Diagram, which includes: 
* define your model rules
* define your owning rules
* define your child rules
* reference to your palette configuration model

**Note: This process takes about 60 minutes for experienced users and may take up to >120 minutes for inexperienced users.**


## Essential: 

There are a number of things you need to know：
* You cannot find your own element types configuration model in the registry provided by Papyrus, therefore you need to hack the model using a text editor.  
* You also cannot find your own palette configuration model in the registry provided by Papyrus, therefore you need to hack the model using a text editor.  
* The metamodel for your Description Language should be UML2: http://www.eclipse.org/uml2/5.0.0/UML  
* You should provide the proper Implementation ID for your PapyrusDiagram, the correct one is: PapyrusUMLClassDiagram
* Below are some examples for the model rules, owning rules and child rules:

`<modelRules xmi:type="representation:ModelRule" xmi:id="_O_9D0TCBEemejazLoa-CDw" permit="true" elementMultiplicity="1" multiplicity="-1"> `  
`        <element xmi:type="ecore:EClass" href="http://www.eclipse.org/uml2/5.0.0/UML#//Package"/>`  
`</modelRules>  `  
`<owningRules xmi:type="representation:OwningRule" xmi:id="_PAAHIDCBEemejazLoa-CDw" permit="true" multiplicity="-1">`  
`         <element xmi:type="ecore:EClass" href="http://www.eclipse.org/uml2/5.0.0/UML#//Package"/>  `  
`</owningRules>`  
`<childRules xmi:type="gmfdiagrepresentation:ChildRule" xmi:id="_PAB8UDCBEemejazLoa-CDw" permit="true"/>`  

Good luck! 😄 