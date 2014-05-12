You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > Insituvolvis


**This plugin is currently NOT part of PIConGPU due to license limitations with the clients to access the visualization stream.** We will change the libraries soon and then include the insitu 3D volume rendering plugin into to open source mainline of PIConGPU. 

### What does this plugin compute?
This plugin provides a 3D live visulazization of field data im PIConGPU. 
The user can interact with the simualtion using the visulisation. 
He/She can pause the simulation at any time and can dynamicly change the camera view using the mouse.
Different data souces (e.g. magnitude electric field, magnetic field, current) can be visulazed.
Two data sources can be visulazed at once. 
Data can be clipped and the transfer function can be adjusted. 
Theoreticaly, visualization using *alpha blending* (working), *maximum intensity projection* (not working well) and *iso surface projection* (instable) can be selected.  

A talk on this plugin can be found at [GTC 2014 - ID S4140](http://on-demand-gtc.gputechconf.com/gtcnew/on-demand-gtc.php?searchByKeyword=S4140&searchItems=&sessionTopic=&sessionEvent=&sessionYear=&sessionFormat=&submit=&select=+).


### How to set it up?

**The server**

In order to set up the *insituvolvis* live visualization, a server that transports the visualzation stream from PIConGPU to the clients has to be starte. 
As part of the *insituvolvis* live visualization, a server aplication is provided. 
It should run on the head node of the cluster to allow data transfer from and to PIConGPU.
On the other hand, only the head node can usually be accessed from ouside by the client application.

The server is simply called `server` and has the following command line options:

| Command line argument | Description |
| --------------------- | ----------- |
| `--port`| Sets the server port for the PIConGPU simulations to connect to. E.g. by starting the server via `server --port 8100`, the port 8100 is open for the visualzation stream from PIConGPU. |
| `--infoport`| Sets the server info port where clients can query a list of available simulations. By default this is a UDP connection on port 8200. |

There is a `run_server.sh` shell script, that set-ups the server with default values. 
The server needs to run **before** the PIConGPU simulation and the client start.


**The client**

The client is the interface to explore and interact with PIConGPU. It connects to the server and privides a GUI to adjust the 3D visulaization.
The client is started by executing the program `./SimpleUIVisClient` or by calling the shell script `./run_client.sh`. 
The client does not support `--help` yet.
It relies on *OpenGL*. Therefore, trasfering the visualization stream via `vnc`is not possible. 

**Working with client and server**

When the client has established a connection to the server, the user is informed about this connection via a print to the cammand line from both the server and the client.
If there is a visualization stream from PIConGPU available, an icon with the name of the simulation is visable on the client side and  a text information is printed on the server side. 
By `clicking` the icon and pressing `enter`, the visualization stream is selsected.
Now, by `pressing F12` the client view switches from selection mode to visualization mode. 
`Pressing F12` again goes back to selection view.
The buttoons `F1` to `F5` open and hide the boxes used to manipulate the visualization.


>Both the server and the client currently need the RIVLib by Sebastian Grottel (TU Dresden, Germany). After this library is replaced, the insituvolvis viszualization will become an official part of PIConGPU.
The RIVLib depends on several other libraries like the [thelib](http://www.thelib.org). 
Compiling is currently not easy.

**PIConGPU**

In order to set up PIConGPU for the insitu 3D live visualization, the following command line arguments can be used:


| PIConGPU command line option | description |
| ---------------------------- | ----------- |
| `--insituvolvis.period` | peridocity of the insitu volume rendering. It can be used to adjust the computational load. If set to `--insituvolvis.period 1` a picture is generated for every simulation time step. If set to zero (default), the insituvolvis plugin is not active. |
| `--insituvolvis.serverip` | Sets the IP adress of the computer running the server application. E.g. `--insituvolvis.serverip 192.168.1.100` |
| `--insituvolvis.serverport` | Sets the port number, at which the server expects the visulaization feed from PIConGPU. E.g. `--insituvolvis.serverport 8100` sets the port to `8100`. |
| `--insituvolvis.imagewidth` | Sets the number of pixels to be rendered for the width of the image. E.g. `--insituvolvis.imagewidth 512`. |
| `--insituvolvis.imageheight` | Sets the number of pixels to be rendered for the hight of the image. E.g. `--insituvolvis.imagehight 512` |
| `--insituvolvis.name` | Sets the name of the simulation, which is used to identify the visulaization feed at the server. E.g.  `--insituvolvis.name VisualizationName1`. |

If the insituvolvis plugin is active and the server/client are running, PIConGPU will stop at the 0th time step and wait till the user `presses the play button`.

> Currently, there are no default values for any of these flags. Every single one has to be set by hand. This might be changed in the future. 

### References
- [In Situ Visualization of a Laser-Plasma Simulation](http://www.hzdr.de/db/Cms?pOid=40353)
- [GTC14 Session](http://registration.gputechconf.com/quicklink/yDQVfj) *The slides will be available soon.*

--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 