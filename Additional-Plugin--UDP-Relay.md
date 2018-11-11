The UDP Plugin allows you to relay UDP data to multiple destinations. 

The relay is compatible with any game using UDP.

Exemple : Sending F1 2017 data to multiple applications :

- Configure F12017 to send data to an unused port, 20779 :
![](https://i.imgur.com/axbe18p.png)

- Configure UDP relay to receive data from 20779 and send it to 20777 and 20778 and click apply,
> Target IP address represents the target device/computer, use 127.0.0.1 to send the data to the local computer

![](https://i.imgur.com/Y4VvLvM.png)

- Configure SimHub to listen to 20778 
![](https://i.imgur.com/8HBueB3.png)

- Configure your motion Rig application to listen to port 20777.

# Limitations

Don't configure the same port in UDP replay source port and in the game settings. The UDP relay has to relay the data to SimHub itself.