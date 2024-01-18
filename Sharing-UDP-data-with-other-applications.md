UDP is one of the multiple technologies used to share the data between the game and external applications.
However UDP data can be received by only one application. To get around this limitation and take profit of any other app you may want, SimHub offers you to "forward" the udp data to another port and/or computer. 


To enable UDP forwarding simply go into the game settings to choose the port and enable it for the games you may want :


**Make sure to use another udp port for forwarding** (for instance simhub receives on 8000 and forward data to 8001). you must then configure the other app to receive data on this port (8001 or 8002 in this example)

If you choose to redirect from the third party app to SimHub, then you can dismiss the configuration alert if available for the current game.

![](https://i.imgur.com/xqIVwVi.png)


![](https://i.imgur.com/1tBSAFb.png)

## FAQs

- Why WRC does not have any redirect available in Simhub ? 

WRC allows multiple packets definitions and multiple sending ports, due to this it's not required to forward data, but it's more appropriate to configure the game appropriately. In addition Simhub uses custom tailored packets definitions only appropriate for its own usage.

- I want to redirect data from a third party app supporting forwarding to SimHub but SimHub complains that the game configuration is not correct. 

SimHub can't know the data will be forwarded, in such case simply dismiss the alert.

- An other software always overwrite the game configuration without asking, preventing to use the forwarding feature.

Please contact the editor of this app, this is definitely an unethical way of doing ;) 


