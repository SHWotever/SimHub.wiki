# Introduction

For low graphical power devices such as Pi or similar you can access a remote rendering instead of using the device itself to render the dashboards. 

In remote rendering mode, the trade is to render the picture on the computer and send it through network, while it releases some pressure on the device CPU, it requires a stable and fast network access and adds some extra CPU usage to the computer (the biggest part being to compress the pictures to be sent.).

Note : this feature is available since 8.2.1

# Limitations
- In remote rendering mode no touch actions is possible.
- To keep constrained the bandwidth the rendered resolution is fixed to 800x480
- It's not possible to detect disconnects/reconnects of the computer, when losing the connection please reload the dashboard using the menu
![image](https://user-images.githubusercontent.com/2207331/212878160-d09f6b2c-9365-4013-8012-0b82b6f7497c.png)


# Accessing remote rendering mode
In order to access remote rendering : 
- Access the web dashboard list as you would usually do. (ie : `http://192.168.1.10:8888`) 
- Add the remote rendering parameter to the url : `http://192.168.1.10:8888?RemoteRender=true`
- Open a dashboard from the list.

# Quality settings
- Picture is compressed as Jpeg, quality and framerate can be controlled using this setting in simhub :
![image](https://user-images.githubusercontent.com/2207331/213118468-1e5c69b6-d3c3-4fcc-a89c-2f81307c3565.png)

Note : Required bandwith is strictly  proportionnal to framerate, while bandwidth raise faster than quality.