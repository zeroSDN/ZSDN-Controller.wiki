After you have finished the installation and built modules you can run the modules.

## Script run-modules.sh

After finishing the installation you can run the _run-modules.sh_. The script needs the _-m_ parameter defining which set of modules to build. It will run the modules as specified in the module set run script. More information about module sets and the build system can be found at [[Build-System]].

Please make sure that all of the modules to start have been built. You can use the _-r_ parameter to rebuild all modules of the selected set of modules.

## Run Modules Individually

You can run modules individually as each module is a separate executable file. All built module executables will be placed in the build folder.

## Graphical Startup Tool (experimental)

For running modules you can also use the experimental JavaFX based graphical tool, as described at [[Quick-Start-JavaFX-Tool]]