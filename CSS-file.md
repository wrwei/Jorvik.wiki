## Default:

CSS for Papyrus did not change, there is a very detailed tutorial in [1]. 

**Note: The it takes to finish this task is largely dependent on the number of Stereotypes you have in your UML profile. For the Webpage profile, it can take 20 minutes for experienced users, and >60 minutes for inexperienced users.**

[1]. https://wiki.eclipse.org/MDT/Papyrus/UserGuide/CSS

## Essential:

Example CSS provided below: 

`[appliedStereotypes~=Web], `  
`[appliedStereotypes~=Webpage], `  
`[appliedStereotypes~=Category], `  
`[appliedStereotypes~=Article] { `  
	`displayName:true;`  
	`elementIcon:false;`  
	`isNameWrap: true;`  
	`bold:true;`  
	`transparency:100;`  
	`followSVGSymbol:true;`  
	`displayIcon:false;`  
`}`  

`/* Hide compartment for all elements - just show the name and related icon. */`  
`Compartment {`  
    `visible:false;`  
`}`  

`/* Show symbol compartment so that text is "pushed" to upper boundary of element. */`  
`Compartment[kind="symbol"]  {`  
    `visible:true;`  
`}`  

`/* Default settings for "Symbol" shapes. */`  
`*.Symbol {`  
	`transparency:100;`  
	`followSVGSymbol:true;`  
	`displayIcon:false;`  
`}`  

`/* Turn on "floating label" for "Symbol" shapes. */`  
`*.Symbol > Label {`  
	`visible:true;`  
`}`  

`/* Turn off "stereotype label" for "Symbol" shapes. */`  
`*.Symbol > Label[type=StereotypeLabel] {`  
	`visible:false;`  
`}`  
