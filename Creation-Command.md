## Default:
# You need to create your creation command for your own UML profile editor so that the model gets initialised properly when you create a diagram using your UML profile editor.   

# There is no way for you to know how to create that, but as a start, check [here](https://www.eclipse.org/forums/index.php/t/1096471/)

**Note: This task takes forever, if you have never done it before.**

Please do not look at the answer, before the time has come.  


## Essential: 

OK OK here it is: 

public class CreationCommand extends ModelCreationCommandBase implements IModelCreationCommand {

	public static final String PROFILES_PATHMAP = "pathmap://resources/website/";
	
	public static final String PROFILE_PATH = PROFILES_PATHMAP+ "model.profile.uml";

	public static final String PROFILE_URI = "=http://website/1.0";

	@Override
	protected EObject createRootElement() {
		return UMLFactory.eINSTANCE.createModel();
	}
	
	@Override
	protected void initializeModel(EObject owner) {
		super.initializeModel(owner);
		Package packageOwner = (Package) owner;

		Profile profile = (Profile) PackageUtil.loadPackage(URI.createURI(PROFILE_PATH), owner.eResource().getResourceSet());
		if (profile != null) {
			PackageUtil.applyProfile(packageOwner, profile, true);
		}

		Profile standardUMLProfile = (Profile) PackageUtil.loadPackage(URI.createURI(UMLResource.STANDARD_PROFILE_URI), owner.eResource().getResourceSet());
		if (standardUMLProfile != null) {
			PackageUtil.applyProfile(packageOwner, standardUMLProfile, true);
		}

		Package umlPrimitiveTypes = PackageUtil.loadPackage(URI.createURI(UMLResource.UML_PRIMITIVE_TYPES_LIBRARY_URI), owner.eResource().getResourceSet());
		if (umlPrimitiveTypes != null){
			PackageImport pi = UMLFactory.eINSTANCE.createPackageImport();
			pi.setImportedPackage(umlPrimitiveTypes);
			packageOwner.getPackageImports().add(pi);
		}
	}
}


