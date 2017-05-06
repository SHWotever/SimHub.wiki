If you get trouble with other hardware using comports you can exclude the com ports to SimHub scan engine:

- Go into simhub folder
- Edit SimHubWPF.exe.config
- Modify the value of "ExcludedComPorts : 
Example for one com port
<add key="ExcludedComPorts" value="COM1" />
Example for multiple com ports
<add key="ExcludedComPorts" value="COM1;COM2" />