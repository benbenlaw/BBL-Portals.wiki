Portals can be created in KubeJS. The script goes inside the kubejs/startup_scripts folder. These are not all of them but the important ones 

#Example 2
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

#Example 2
console.info('Hello, World! (Loaded startup example script)')

PortalEvents.register(event => {

    const tpContinue = Java.loadClass("com.benbenlaw.portals.util.ShouldTeleport");

    //Overworld
    event.create()
        .returnDim("minecraft:overworld", true)
        .frameBlock("minecraft:dirt") // required
        .lightWithItem("minecraft:stick") // required
        .setDestination("minecraft:the_nether") // required
        .portalTexture("nether")
        .showParticles(false)
        .showInJEI(false)
        .tint(0x87CEEB) // Sky blue color for portal blocks
        .returnTint(0x87CEEB) // Optional, can be used to change the retunr portal color 
        .beforeTeleportation(entity => {
            if (entity.isPlayer()) {
                entity.tell('Before teleport!')
            }
            return tpContinue.CONTINUE_TP // can also be tpContinue.CANCEL_TP to prevent tp based on whatever you want
        })
        .inPortalAmbienceSound('minecraft:entity.tnt.primed', 1.0, 1.0) // (sound, pitch, volume)
        .afterTeleportationAmbienceSound('minecraft:block.end_portal.spawn', 1.0, 1.0) // (sound, pitch, volume)
        .afterTeleportation(entity => {
            if (entity.isPlayer()) {
                entity.tell('After teleport!')
            }
        })
        .retainPortalSize(true) //retains the enterance portal size when creating the exit portal 
        .circlePortal() //creates a circle (ish) portal gframe, any diameter from 4 to 21. set size using .forcedSize with the width as diameter
})

```

Below is a further expanded version using custom sounds as well as hooking into the pre and post event for traveling 

```js
PortalEvents.register(event => {

    const tpContinue = Java.loadClass("com.benbenlaw.portals.util.ShouldTeleport");

    //Overworld
    event.create()
        .returnDim("minecraft:overworld", true)
        .frameBlock("minecraft:dirt") // required
        .lightWithItem("minecraft:stick") // required
        .setDestination("minecraft:the_nether") // required
        .portalTexture("nether")
        .showParticles(false)
        .showInJEI(false)
        .tint(0x87CEEB) // Sky blue color
        .beforeTeleportation(entity => {
            if (entity.isPlayer()) {
                entity.tell('Before teleport!')
            }
            return tpContinue.CONTINUE_TP // can also be tpContinue.CANCEL_TP to prevent tp based on whatever you want
        })
        .inPortalAmbienceSound('minecraft:entity.tnt.primed', 1.0, 1.0) // (sound, pitch, volume)
        .afterTeleportationAmbienceSound('minecraft:block.end_portal.spawn', 1.0, 1.0) // (sound, pitch, volume)
        .afterTeleportation(entity => {
            if (entity.isPlayer()) {
                entity.tell('After teleport!')
            }
        })
})

```