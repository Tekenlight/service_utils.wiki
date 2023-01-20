It is a tool to build executable code in a evlua repository and deploy the code to local or system repositories.
Usage : \
 Just write following command in a evlua repository :

Local Deployment:
```
  build 
  deploy local
```
System Deployment:
```
  build
  sudo deploy system
```

* **Build** : The command build creates a make file(GNU make) which executes or generate lua code from xml files. \
Following are the directories and their corresponding operations : 
  * val : Converts the xml file present in the folder into a lua file(Using tool gval).
  * ddl : Converts the xml file present in the folder into a lua file(Using tool gtbl).
  * src : Compiles the lua file and creates a directory for the files in build/src.
  * idl : Converts the xml file present in the idl folder into a lua file(Using tool gidl).
  * xsd : Converts the xsd file present in the xsd folder into a lua file(Using tool gidl).
* #### _The resultant structure of a repository is a subset of the following structure :_
  <img src="https://user-images.githubusercontent.com/94963990/212743345-7f944069-335c-4db4-94f4-3e441a71cb7d.png" alt="drawing" width="400" height="400"/>