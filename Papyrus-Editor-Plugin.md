## Default:
You need to implement some extension points if you want to get your Papyrus profile editor plug-in up and running. Here are some hints:  

1. You need to define an ecore uri mapping for your creation class to have access to the path of your UML profile. To do this, you need to implement the extension point: org.eclipse.emf.ecore.uri_mapping 
2. You need to register your UML profile through the extension point: org.eclipse.papyrus.uml.extensionpoints.UMLProfile  
3. Finally you need to register your architecture model for Papyrus to pick it up, through the extension point: org.eclipse.papyrus.infra.architecture.models

**Note: This process takes about 10 minutes for experienced users and may take up to >20 minutes for inexperienced users.**


## Essential: 

Please refer to the example below as an reference to your solution:

`<?xml version="1.0" encoding="UTF-8" standalone="no"?>`  
`<plugin>`  
  `  <extension point="org.eclipse.papyrus.uml.extensionpoints.UMLProfile">`  
    `    <profile description="website Profile" name="website Profile" path="pathmap://resources/website/model.profile.uml" provider="Epsilon"/>`  
  `  </extension>`  
  `  <extension point="org.eclipse.emf.ecore.uri_mapping">`  
    `    <mapping source="pathmap://resources/website/" target="platform:/plugin/org.papyrus.website/"/>`  
  `  </extension>`  
  `  <extension point="org.eclipse.papyrus.infra.architecture.models">`  
    `    <model path="resources/website.architecture"/>`  
  `  </extension>`  
`</plugin>`  


Good luck! 😄 