Can be used inside a mod 

Note for 26.1.2 Level.END.location() becomes Level.END.identifier() as per vanilla change everything else should work . See from https://github.com/benbenlaw/BBL-Portals/blob/5652098418cf92f1cf1b144d5930952c034f2d3d/src/main/java/com/benbenlaw/portals/Portals.java#L78 to see more examples of portals 

Add this to mod constructor
```js
eventBus.addListener(this::commonSetup);
```

```js
private void commonSetup(FMLCommonSetupEvent event) {
        event.enqueueWork(() -> {
            CustomPortalBuilder.beginPortal()
                    .frameBlock(Blocks.DIAMOND_BLOCK)
                    .lightWithItem(Items.FLINT_AND_STEEL)
                    .destDimID(Level.END.location())
                    .customFrameTester(Portals.VANILLAPORTAL_FRAMETESTER)
                    .tintColor(45, 65, 101)
                    .portalTexture(PortalTextures.MOLTEN)
                    .registerPortal();
        });
})
```
You can also change the sound and have certain things happen post and pre teleportation

```js
            event.enqueueWork(() -> {
                CustomPortalBuilder.beginPortal()
                        .frameBlock(Blocks.DIAMOND_BLOCK)
                        .lightWithItem(Items.FLINT_AND_STEEL)
                        .destDimID(Level.END.location())
                        .customFrameTester(Portals.VANILLAPORTAL_FRAMETESTER)
                        .tintColor(45, 65, 101)
                        .portalTexture(PortalTextures.MOLTEN)
                        .showInJEI(false)
                        .registerBeforeTPEvent(entity -> {
                            if (entity instanceof Player player) {
                                player.sendSystemMessage(Component.literal("Before teleport!"));
                            }
                            return ShouldTeleport.CONTINUE_TP;
                        })
                        .registerInPortalAmbienceSound(player -> new PortalSoundEvent(SoundEvents.TNT_PRIMED, 1.0F, 1.0F))
                        .registerPostTPPortalAmbience(player -> new PortalSoundEvent(SoundEvents.END_PORTAL_SPAWN, 1.0F, 1.0F))
                        .registerPostTPEvent(entity -> {
                            if (entity instanceof Player player) {
                                player.sendSystemMessage(Component.literal("After teleport!"));
                            }
                        })
                        .registerPortal();
            });
```