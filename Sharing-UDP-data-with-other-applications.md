UDP is one of the multiple technologies used to share the data between the game and external applications.
However UDP data can only be received by only one application. To get around this limitation and take profit of any other app you may want, SimHub offers you to "forward" the udp data to another port. 

To enable UDP forwarding Simply go into the game settings to choose the port and enable it for the games you may want :

Make sure to use a another udp port for forwarding (for instance simhub receives on 20777 and forward data to 20778). you must then configure the other app to receive data on this port (20778 in this example)

![](https://i.imgur.com/ykiuJiF.png)

For more complex use cases (multiple redirections, another IP ...) you can use the UDP relay plugin : https://github.com/zegreatclan/SimHub/wiki/Additional-Plugin--UDP-Relay