ZSDN provides a module build system, based on CMake, to build the controller modules. 

## Building

For building zeroSDN modules you need a initialized clone of the zeroSDN repository. You can either install it manually [[TODO]] or use a provided VM Image [[TODO]].

In your zeroSDN folder you can run the script _build-modules.sh_. 
[[Build-System#module-sets]]


## Exporting


## Module Set Definition

A module set defines a set of controller modules. The definition consists of two files:
* Module File List <name>.txt: Defines a list of all module types in this module set. The first line contains the module description, followed by the list of modules, one in each line. C++ modules with the prefix "cpp/", Java modules with the prefix "java/".
  * Example _custom.txt_:
    <pre>
      Your description.
      cpp/MyCppModule
      java/MyJavaModule
    </pre>
* Module Run Script <name.sh>: Script define how to run the modules. This is useful for running modules on a single node. You can define which modules to run. You can define the module run parameters and start modules one or multiple times. The parameter _$1_ defines the module executable folder and the parameter _$2_ the configuration file.
  * Example _custom.sh_:
    <pre>
      ...

      # Define module starts
      modulStarts=("$1/MyCppModule $2" "java -jar $1/MyJavaModule.jar")

      # Run module starter
      java -jar $1/module-starter.jar "${modulStarts[@]}"
    </pre>

The script _run-modules.sh_ will run a given module set using its module run script. You can also start single modules directly or use your own custom run scripts.