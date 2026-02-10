Can be used inside a mod 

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