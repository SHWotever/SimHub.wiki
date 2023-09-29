# Overlay design

Make sure to set a transparent or half transparent background to each screen.

# Game requirements 

Make sure to set your game in windowed or borderless windowed mode, vsync is strongly suggested for optimal performances.

# Performances

SimHub overlays are not a d3d graphic hook, it's a series of borderless windows shown over the game. In these conditions the result can vary a lot depending of your hardware/game settings and the GPU/CPU load. 

- Performances will vary a lot depending of the game settings. Make sure to enable vsync when possible.

- Reduce the overlay surfaces as much as possible (space taken on the screen, even if totally transparent have an impact)

- Try to enable the HTML rending mode of simhub (accessible by clicking on the gear on each overlay)


![image](https://github.com/SHWotever/SimHub/assets/2207331/759dc7b7-2b01-4463-bf1b-f31a6ee22e76)

- GSync or free sync can block simhub rendering when configured to sync both desktop and fullscreen apps (configure it back to default for fullscreen apps only), you can also configure exceptions for simhub in the driver control panel.

- Overall if your game configuration doesn't leave GPU power to SimHub (by using FPS limiter, vsync, appropriate game quality settings...) SimHub won't render properly, on a safe side make sure that your GPU load is not above 90-95% load when running the game but not SimHub (Task manager now gives that information, or any of your favourite system monitoring utility).

- Disable any "game focus" utility (windows game mode, Norton game optimizer), those applications will eventually prevent any other applications to have the required CPU/GPU to do the required work.

- If despite all those settings rendering is still slow make sure to disable third party plugins in SimHub settings to ensure one of them is not the culprit by disabling them.

- _"My computer is a "beast", I don't see why I would have to care about performances"_ ... As counterintuitive as it may feel, the better is your computer, the best you can use the last few free ressource bits of your GPU for your game and prevent Simhub from running correctly. Following the advices listed above will allow to let it "breath".


# Overlays size limit

To avoid oversized overlays causing performances issues, a size (surface) limit exists.

Width * Height must be below or equals to 800 * 600 (480 000‬ pixels).
For instance : 
- 800 * 600 overlay will be allowed 
- 800 * 800 overlay will be blocked
- 300 * 1200 overlay will be allowed (400 * 1200 is below 800 * 600)

When going over the limit a warning will be displayed and  it will be only possible to create an new layout from the overlay, adding to an existing overlay layout will be disabled :

![](https://i.imgur.com/x3DQKRX.png)

# PCARS 2 / AMS 2

Project cars 2 / AMS 2 does not offer borderless option in the menu, you can enable it using startup options inside steam :

```
-windowed -borderless
```
![](https://i.imgur.com/MRHO0i4.png)
