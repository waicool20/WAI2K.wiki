WAI2K provides a simple framework to ease and simplify the automation of new maps, before we can begin you will need to setup a proper development environment, we recommend downloading [IntelliJ IDEA](https://www.jetbrains.com/idea/), you will be able to edit and make changes to your code on the fly and even while WAI2K is running with the built-in debugger. It's not necessary, you can still choose to edit code using a simple text editor but it's highly recommended. 

# Map Runners

Currently we call all the code necessary to carry out the automation of a map - Map Runners. In the code hierarchy this is what it looks like

```
             MapRunner
             /       \
            /         \
AbsoluteMapRunner   HomographyMapRunner
       /                     \
      /                       \          
 0-2-Ex, 8-1N etc.        0-2, X-6, 2-4N
```

[MapRunner](https://github.com/waicool20/WAI2K/blob/master/modules/core/src/main/kotlin/com/waicool20/wai2k/script/modules/combat/MapRunner.kt)

[AbsoluteMapRunner](https://github.com/waicool20/WAI2K/blob/master/modules/core/src/main/kotlin/com/waicool20/wai2k/script/modules/combat/AbsoluteMapRunner.kt)

[HomographyMapRunner](https://github.com/waicool20/WAI2K/blob/master/modules/core/src/main/kotlin/com/waicool20/wai2k/script/modules/combat/HomographyMapRunner.kt)

# Assets for Maps  

Assets are placed in their relevant named directory inside `assets/combat/maps/`

_Absolute_ maps perform no image matching on map nodes and blindly click a region assuming the thing of interest is there, they require:  
* [map.json](https://github.com/waicool20/WAI2K/blob/master/modules/assets/combat/maps/8-1N/map.json)   
 
Co-ordinates are measured x,y,w,h and describe a rectangle within the screen region.
```
0,0---------------2159,0
|                 |
|                 |
0,1079------------2159,1079
```

Nodes represent sub-regions like these:  
![Nodes](https://cdn.discordapp.com/attachments/418194464054575104/779291643441709056/unknown.png)

_Homography_ maps use an AI model to estimate where nodes are in the game viewport, they require:   
* [map.png](https://github.com/waicool20/WAI2K/blob/master/modules/assets/combat/maps/0-2/map.png)    
* [map.json](https://github.com/waicool20/WAI2K/blob/master/modules/assets/combat/maps/0-2/map.json) 
  
The map.png is what the emulator screenshot will be compared to for node prediction, map.json lists the nodes of interest in relation to map.png. i.e measured from the image, not the whole screen.  

Matching will only occur in `(x455, y151, w1281, h929)` defined as window in MapRunnerRegions.kt, stitching together images or multiple is possible for very large maps.  

It is recommended to use the "Take Screenshot" button on the device tab in WAI2K to get a screenshot the cropping it with the marquee tool in a program like GIMP to make the asset. You can also set it to a fixed 1:1 ratio to record the node locations.  

 ##  Matching accuracy  
Unless you enjoy annotating maps to improve the model, for best results when using homography try:  
* Taking a screenshot when the clouds are not obscuring too much information
* Keeping it slightly larger than the relevant area for more "information"
* Making the nodes a square
* Zooming out so the game is scaled closer to the reference image  

# Common scripting functions  
Override the `begin()` and put the logic in there. 
Most maps will need something special done to them on the first sortie or after an app restart, use `gameState.requiresMapInit`  

`deployEchelons` will return any nodes where the doll in slot 2 does not have enough rations, which can be used to full supply a team for the first run or if something goes wrong. _Mostly consistent_

Clicking through battle drops is done automatically through 3 methods with pros and cons (feel free to write you own though!) they throw a timeout exception and restart if something goes wrong which can be adjusted in combat preferences  
  
1. `waitForTurnEnd()`; stops after x fights, good for maps with no random enemies  
2. `waitForTurnAndPoints()`; OCRs the turn and players Action Points to stop, good for movement with a variable amount of battles. OCR usually doesn't screw you  
3. `waitForTurnAssets()`; pass this a _listof_ assets/thresholds for template matching, assets can be anything (UI elements, map background details etc) returning when all are on screen. Used for difficult maps with multiple turns and troublesome enemy movement. Also the most jank.  

# Delays  
Many MapRunner functions have build in static delays between clicks in addition to the Mouse delay in preferences, it may be prudent to add extra delay()'s for long animations to prevent missclicks opening up menus you don't want and reducing restarts.

`gameState.delayCoefficient` attempts to estimate the emulator lagging as app runs longer and GFL leaks and slows down. Network hiccups and the loadwheel of death are still a problem (and hanging when skills training finished in the main base screen, thanks Mica).  
Ultimately results will depend on your hardware specs and emulator resources allocated.


WIP - Might finish this when I feel more motivated, some of this might get outdated meanwhile, so read the code comments in the individual files linked above (they are fairly extensive!) and use 0-2 or 0-2-Ex as examples <3
