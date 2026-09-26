Performance on any handheld is dependent on settings both of the modlist itself and on the system level of your handheld and OS. This means you will need to get familiar with the software that comes with your handhled - where some of these settings are, we can’t really help with, google will be more helpful.   

Some settings can be handled on an OS level _and_ by the game, which can cause conflicts. Here is a list of things you should leave to the game: 
- Resolution, just leave it at native resolution for the handheld's screen.  
- Driver/system level upscaling or Frame Generation.  
- Input - have all the main xbox/controller input options set to default. You can configure things like back paddles be whatever you want.  

Settings you should do on an OS level
- FPS limit - it’s recommend you set one since it leads to smoother performance.  
- TDP/Watt, this is the power limit of the main processors aka the CPU and GPU.
- Vram, for systems with 16gb shared pool you should set it to 4gb. For systems with 24gb or more you should use 8gb.  

Setting these three together with the resolution of the game is important to get the performance you want when running the game. To help you get started with that, we made this overview of resolution, watts and framerates.

_Disclaimer: This is based on testing with Xbox Ally X and Steam Deck, both running SteamOS - performance for other chips is based from there._

Deck/Low
|   | 720p/800p | 1080p |
| ------------- | ------------- |------------- |
| AMD Z2E  | 11w - 30fps 23w - 45-60fps*| 13w - 30fps 25w - 45-60fps*|
| AMD Z1E and Z2  | 14w - 30fps 26w - 45-60fps* |16w - 30fps 28w - 45-60fps*|
| AMD Z1  | 15w - 30fps |xxxx|
| AMD Z2A and Deck  | 15w - 40fps |xxxx|

Handheld/Medium
|   | 720p/800p | 1080p |
| ------------- | ------------- |------------- |
| AMD Z2E  | 13w - 30fps 25w - 45-60fps*| 16w - 30fps 27w - 45-60fps*|
| AMD Z1E and Z2  | 16w - 30fps 28w - 45-60fps* |19w - 30fps 30w - 45-60fps*|
| AMD Z1  | 18w - 30fps |xxxx|
| AMD Z2A and Deck  | 15w - 40fps with FSR (not recommended) |xxxx|

_*CPU bound, adding more watts won't help._

To tweak the resolution you need to edit SSEDisplayTweaks.ini in the Tuxborn - Settings directory. You can get there from your OS by going to `../Tuxborn/mods/Tuxborn - Settings/SKSE/Plugins`, or from MO2 by double clicking Tuxborn - Settings. 

The line you want to edit is #ResolutionScale=0.75, don’t edit the resolution line above it or you will end up with a small screen. Remove the # and edit the number to get the resolution you want. The resolution will be lower by N x Resolution, so ResolutionScale=0.50 @ 2560 x 1600 = 1280 x 800. Here under is a list to save you the math. 

1920x1200 - Claw (A)8, Legion Go Gen 2, Go S 
* ResolutionScale=0.66 ~ 1280x800
* ResolutionScale=0.50 = 960x600
* ResolutionScale=0.75 = 1440x900

1920x1080 - Xbox Ally (X), Rog Ally (X), Claw 7, Claw A1m
* ResolutionScale=0.66 ~ 1280x720
* ResolutionScale=0.50 = 960x540
* ResolutionScale=0.75 = 1440x810

2560x1600 - Legion Go 
* ResolutionScale=0.50 = 1280x800
* ResolutionScale=0.75 = 1920x1200

Using FSR with Community Shaders is another option. 1080p with the quality or balanced presets should perform the same as running 720p as your render resolution. See [here](https://github.com/Omni-guides/Tuxborn/wiki/Upscaling-and-framegen) how to turn that on.


