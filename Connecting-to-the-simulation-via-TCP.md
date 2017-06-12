After you created your model in the IDE, you can connect to it via TCP. (Currently, it's only possible from the localhost at the port 8888, but it's very easy to modify the connection parameters in the _fluidsim_client.py_ file. You have to modify the _server = fluidsim_server.Server("localhost", 8883, simulator)_ line.)

For Python, you can 