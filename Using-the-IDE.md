In this wiki-page, there is a quick introduction into the usage of the IDE.

First, you have to install the Python 2.7 to use this program. Because it only uses standard Python libraries, you won't have to install any other prerequisite.

After that, you have to download the source directory from GitHub and you have to run the _fluidsim_client.py_ script. This script starts the IDE and also starts a local server on port 8883. 
The usage of this server is described by an other tutorial.

On the fallowing picture, you can see the freshly opened client window.

![Blank IDE](https://raw.githubusercontent.com/wiki/LorinczMate1990/FluidControlSim/blank_ide.png)

On the upper part there is a menu bar with all functionalities.
To start a new model, you have to add firstly a new container by clicking on the "New container" button.
By clicking on it, the fallowing window will appear.

![Adding new window](https://raw.githubusercontent.com/wiki/LorinczMate1990/FluidControlSim/adding_new_container.png)

The **Max. water level** and **Area** will determine the max capacity and shape of the container. The **Baseheight** is currently ignored. 
If the **Static container** checkbox is set, the fluid level won't change during simulation. The static containers can act as fluid source or sink. (Of course you can set the fluid level manually during the simulation.) 

After you press the **Save** button, nothing visible will happen, but inside the simulation, the new container is existing. After pressing the button "Refresh", the newly created container will appear on the top left corner. You can move it by the mouse. 

The newly created container is empty but with double click, you can open a window where you can set the fluid level and temperature of the container.

![](https://raw.githubusercontent.com/wiki/LorinczMate1990/FluidControlSim/edit_container.png)

After saving and **refreshing** the simulation, the modified container will appear. On the graphical scene, you can see the water level and the temperature both by text and by shape/color.

For testing the active elements, you will need an other container. I put six containers on my simulation scene to demonstrate all active elements.
![](https://raw.githubusercontent.com/wiki/LorinczMate1990/FluidControlSim/six_container_simulation.png)