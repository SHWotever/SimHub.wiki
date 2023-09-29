SimHub overlays and dashboards are not using d3d graphic hack, it's a series of borderless windows shown over or aside the game. In these conditions the result can vary a lot depending of your hardware/game settings and the GPU/CPU load. 

> _"My computer is a "beast", I don't see why I would have to care about performances"_ ... As counterintuitive as it may feel, the better is your computer, the best you can use the last few free ressource bits of your GPU for your game and prevent Simhub from running correctly. Following the advices listed below will allow to let it "breath".`



- Overall if your game configuration doesn't leave GPU power to SimHub (by using FPS limiter, enabling vsync, appropriate game quality settings...) SimHub won't render properly, on a safe side make sure that your GPU load is not above 90-95% load when running the game but not SimHub (Task manager now gives that information, or any of your favourite system monitoring utility).

- GSync or free sync can block simhub rendering when configured to sync both desktop and fullscreen apps (configure it back to default for fullscreen apps only), you can also configure exceptions for simhub in the driver control panel.

- When using overlays, reduce the overlay surfaces as much as possible (space taken on the screen, even if totally transparent have an impact)

- Try to enable the HTML rending mode of simhub (accessible by clicking on the gear on each overlay/dash), this can be configured globally or per dashbaord/overlay

![image](https://github.com/SHWotever/SimHub/assets/2207331/759dc7b7-2b01-4463-bf1b-f31a6ee22e76)


- Disable any "game focus" utility (windows game mode, Norton game optimizer), those applications will eventually prevent any other applications to have the required CPU/GPU to do the required work.

- If despite all those settings rendering is still slow make sure to disable third party plugins in SimHub settings to ensure one of them is not the culprit by disabling them.

- Some Dashboards/overlays are more heavy than others, the CPU/GPU requirements will increase with the complexity, try first the stock SimHub Dashboards/Overlays, they are made to be lightweight enough to cover most conditions.




