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

[MapRunner](https://github.com/waicool20/WAI2K/blob/master/src/main/kotlin/com/waicool20/wai2k/script/modules/combat/MapRunner.kt)

[AbsoluteMapRunner](https://github.com/waicool20/WAI2K/blob/master/src/main/kotlin/com/waicool20/wai2k/script/modules/combat/AbsoluteMapRunner.kt)

[HomographyMapRunner](https://github.com/waicool20/WAI2K/blob/master/src/main/kotlin/com/waicool20/wai2k/script/modules/combat/HomographyMapRunner.kt)


WIP - Might finish this when I feel more motivated, some of this might get outdated meanwhile, so read the code comments in the individual files linked above (they are fairly extensive!) and use 0-2 or 0-2-Ex as examples <3
