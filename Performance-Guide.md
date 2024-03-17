# START HERE

This guide is here to help increase the performance of Wabbajack lists on the Steam Deck, but the same steps also work for any Windows or Linux machine. I do all my modifications on Windows, but the tools/steps used should in theory also work on linux with some modifications depending on your set-up. 

Before you start any of the guides, there are a couple of points you need to be aware of:

* This will void your official support of the list you are trying this on, no exceptions. Don’t post your issues during or after these guides in the support channels.

* If you need help during any of the steps the best place to ask is in the modification channel of whatever list you are using, if there is any. When asking for help, be as precise as you can be with your question/issue.

* Manage your expectations, this will help increase performance, but will not make a list like Ro or Vagabond work on a Steam Deck.

* I willn’t promise that this guide will always be up-to-date, things might change with any tools/mods covered. When in doubt, I recommend checking for any instructions on the nexus pages of the mod.

* If you follow the steps and recommendations in here none of the changes you will make will be destructive and are perfectly reversible. Just by switching back to profile the list came with and maybe restoring a backed up stockgame folder. 

* Every list is different, that is why this guide can’t always be super detailed and you will need a bit of knowledge about modding and how MO2 works. Checkout this guide to learn some of the basics: https://github.com/LivelyDismay/Learn-To-Mod/wiki.

* The impact on graphics will depend on how far you go with some settings and how sensitive you are to these changes. Personally I don’t find them super noticeable on the small screen of the Steam Deck. 

* Feel free to report in the unofficial-linux-help channel in the Wabbajack discord on what list you have gotten to work on the Steam Deck. Even better is you send some screenshots, so that other people will know how it will look.

* Again this will void any official support for the list you are using. 

**_-IMPORTANT-_** Before you make any change you will need to make a new profile in MO2, you can do this by clicking on the figure/id card in the top left. Then select the profile you want to change and select copy, then name it something recognizable like Deck or Performance. **_-IMPORTANT-_**

![1](https://github.com/Ouruboros/Wabbajack-Modlist-Linux/assets/163720224/bde31b66-31f1-4905-944d-98a112e1bea8)

![2](https://github.com/Ouruboros/Wabbajack-Modlist-Linux/assets/163720224/87cd28c6-df81-46fe-844b-8b3f01026ca5)
This and other steps might look a bit different based on the skin that is used in the list, but the buttons should be in the same place. The same is true for all steps in this guide.

## Performance cheat sheet:
You will want to start with a guide that helps resolve the biggest bottleneck you have on your system and then move on to the next bottleneck you can see, until you are happy with your fps. To find the bottleneck with your Wabbajack list you will need to use a performance monitoring tool. On the Steam Deck you can use the build in tool, click the button with the 3 dots under the trackpad-> lighting bold -> Performance Overlay 2. On linux you can use MangoHud: https://github.com/flightlessmango/MangoHud and for Windows there is MSI Afterburner: https://www.msi.com/Landing/afterburner/graphics-cards. 

For the GPU you will want to look at the percentages, 95+ will likely mean you have a GPU bottleneck. For Vram you will want to check how most of the total is used, if you are near or at the max you have a bottleneck. On the Steam Deck Vram and ram share the same 16gb, so you will need to look at both. A CPU bottleneck is harder to see, because of the lack of proper multicore support. Resulting in low cpu usages, while still running into a bottleneck on modern CPUs. The best way to tell is to see if the CPU percentage stays locked, while your fps is going down. Good places to test are Riverwood, Falkreath, Whiterun stables and Solitude docks.

| Guide  | Game | Bottleneck | Impact |
| ------------- | ------------- |------------- |------------- |
| Replacing ENB with Community Shaders | Skyrim SE  | GPU  | A different look, but not necessarily better or worse. CS sticks closer to vanilla than most ENBs.  |
| Using Bethin Pie to make a performance ini | Skyrim SE or Fallout 4  | GPU and CPU  | Depending on how low you go with the presets, the lower the presets the bigger the impact.|
| Installing the Upscaler mod | Skyrim SE or Fallout 4 | GPU | A slight blur or artifacting on some things in motion. Depending on your settings and resolution. |
| Optimization of textures with vRAMr | Skyrim SE | Vram | A lower texture resolution. The impact will depend on your resolution, screen size, and how close you get to the texture. Not really that noticeable on the Steam Deck. |
| Running DynDOLOD with a lower preset | Skyrim SE | GPU and CPU | Will make distant stuff more closer in look to vanilia. Not really that noticeable on the Steam Deck. |
| Removing mods from a list | Skyrim SE or Fallout 4 | - | Will depend on what you remove. |
