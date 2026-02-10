Portals can be created in KubeJS. The script goes inside the kubejs/startup_scripts folder. These are not all of them but the important ones 

```js
PortalEvents.register(event => {

    //Overworld
    event.create()
        .returnDim("minecraft:overworld", true) //Optional, defaults to the overworld
        .frameBlock("minecraft:dirt") // required

         //One of these required
        .lightWithItem("minecraft:stick") //A item to be used to light portal
        .lightWithFluid("minecraft:lava") //fluid eg bucket of lava will work here and consume the fluid
        .lightWithWater() // lights with a water bucket like the aether mod


        .forcedSize(int, int) //Optional, width and height
        .setDestination("minecraft:the_nether") // required
        .portalTexture("nether") //Optional, can be either "default", "nether" or "molten"
        .showParticles(false) //Optional, defaults to true 
        .onlyLightInOverworld() //Optional, light portal only in the Overworld

        //Portal Types
        flatPortal() //Optional, end like portal


        .tint(0x87CEEB) // Sky blue color
        .tintColor(45, 65, 101) // as rgb only use one
})
```