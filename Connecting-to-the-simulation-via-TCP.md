[After](https://github.com/LorinczMate1990/FluidControlSim/wiki/Using-the-IDE) you created your model in the IDE, you can connect to it via TCP. (Currently, it's only possible from the localhost at the port 8883, but it's very easy to modify the connection parameters in the _fluidsim_client.py_ file. You have to modify the _server = fluidsim_server.Server("localhost", 8883, simulator)_ line.)

# Using the NetworkSimulatorFacade class

If you write your control application in Python, you can use the NetworkSimulatorFacade class, which has everything to connect to or manipulate your model. If you use other platforms, you have to implement the JSON messages. 

The NetworkSimulatorFacade has a constructor and 17 public methods. The constructor needs a socket which is connected to the running client. 
```
function test() {
  console.log("notice the blank line before this function?");
}
```