We provide an still experimental start-up tool with which you can easily start and stop instances of ZSDN modules. You can find the executable under "util/startup-selector/target".
Once the program is started you should see the UI with the following functions:


![ZeroSDN StartUpSelector initial screen](http://alki.square7.de/zsdn/start1.png)

*1. _Load Modules_*  
Here you can specify a path to a folder from which then all executables of ZSDN Modules are loaded into the application recursively (lists also modules in subdirectories).

*2. _Add_*  
If you click the button 'add' you also have the possibility to add another module to the list manually. You need to add the additional information, e.g. path to the module, on your own. For details see also how to edit an existing module.


![ZeroSDN StartUpSelector initial screen](http://alki.square7.de/zsdn/start2.png)

*3. _Edit_*  
In the picture above you can see the windows that appears if you want to edit existing module. It looks the same if you want to add a new one. As you can see you can add/change here the following configurations:
* _Module Name_: The name the module should carry, for example 'SwitchAdapter'.
* _Description_: Here you may add a description of this module that is displayed in the tool afterwards.
* _Path_: The path to the folder containing the compiled executable of the module. If you add modules via 'Load Modules', this is filled in automatically.
* _Config File_: Every modules needs a config text file which contains the specified configuration the module should be started with. You can find a default config file under "/ZSDN-Controller/config/default.config".
* _Additional Parameters_: Your module may need to be started with some additional parameters. You can add theme here, each separated by ' '(space). If you wish no additional parameters, you can leave this field empty.

*4. _Remove_*  
Here you can remove an existing module from the list.

*5. _Start All_*  
Press this button to start all modules that are currently in the list. 
If starting was successful, they will change their state from 'Stopped' to 'Running'.

*6. _Stop All_*  
This shuts down every module that is currently running. Their state should then change from 'Running' to 'Stopped'.

*7. _Start_*  
This starts the specific module that you have selected from the list on the left side. Once it is running, you can see it's console- and logging output in the area above.

*8. _Stop_*  
This shuts down the selected module. You should see a message in the output area that the module has been stopped after you pressed this button.

*_Saving the list_*  
Additionally you can save the current module list over the _File_ menu on top. It will be saved as an xml file which can be loaded again the next time you start the application.

*_How to create a module list:_*
* Click on "Load Modules" and select a directory containing the modules.
* Then select the modules in the module list on the left side.
* Click on "edit"
 * You need to select a config file in order to run a module. 
We provide a example config file under "/examples/example-configs/zmf_module.config"
 * If needed, also add parameters separated by a blank (e.g. for SwitchAdapter "1.3 6633" for OpenFlow version and port)
* If you selected a config file and possible parameters, you now can start the module
* You can also save the created module list by clicking on "File" at the menu bar. 
You then can save it as a .xml file