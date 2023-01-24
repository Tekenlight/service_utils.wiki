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
Build needs an input rockspec.lua file, which has user specifications for rockspec file for the particular module. The structure of input file is given below : 
```
local basic_file = {
	product = "[<product_name>]",
	package = "[<name_of_the_package>]",
	version = "[<version, e.g. 0.1.0-1>]",
	ref_common = "[<module where common files are kept, e.g. service_common>]",

	description = {
		summary = "<short summary for package>",
		detailed = [["<detailed summary>"]],
		license = "<License for the rock>",
		homepage = "[<for, e.g https://github.com/BIOP/registrar>]"
	},

	dependencies = {
                [<"Other rocks on which this package depends, One can specify the version also, for e.g.">]
		"lua >= 5.3, < 5.5"
	},

	source = {
		url = "[<source_url_of_lua_files, for e.g git://github.com/BIOP/registrar>]",
		tag = "<tag>",
	},

	build = {
		type = "builtin",
		modules = {
		}
	}
}

return basic_file;
```
You can refer to [rockspec file](https://github.com/luarocks/luarocks/wiki/Creating-a-rock) for better understanding of basic structure of rockspec file.

* **Build** : The command build creates a make file(GNU make) which executes or generate lua code from xml files. \
Following are the directories and their corresponding operations : 
  * val : Converts the xml file present in the folder into a lua file(Using tool gval).
  * ddl : Converts the xml file present in the folder into a lua file(Using tool gtbl).
  * src : Compiles the lua file and creates a directory for the files in build/src.
  * idl : Converts the xml file present in the idl folder into a lua file(Using tool gidl).
  * xsd : Converts the xsd file present in the xsd folder into a lua file(Using tool gidl).
* #### _The resultant structure of a repository is a subset of the following structure :_
  <img src="https://user-images.githubusercontent.com/94963990/212743345-7f944069-335c-4db4-94f4-3e441a71cb7d.png" alt="drawing" width="400" height="400"/>