```js
// Extract the necessary arguments from the start
const [tokenD, tokenScale] = await pf2eAnimations.macroHelpers(args);

// Find the text tile
const textTile = Tagger.getByTag("Text Tile");

if (!args.length) args[0] = await Sequencer.EffectManager.getEffects({ origin: "aura-effect-blacklight", source: tokenD }).length ? "off" : "on";

const gridUnits = 13;

if (args[0] == "on") {
    new Sequence({ moduleName: "PF2e Animations", softFail: true })
        .effect()
            .file("jb2a.fog_cloud.01.white", true)
            .atLocation(tokenD)
            .persist(true)
            .attachTo(tokenD)
            .belowTokens(true)
            .mask(textTile)
            .belowTiles(false)
            .tint("#ff1a1a")
            .zIndex(-10)
            .origin("aura-effect-blacklight")
            .name("Blacklight")
            .size(gridUnits, { gridUnits: true })
        .play();
} else if (args[0] == "off") {
    await Sequencer.EffectManager.endEffects({ origin: "aura-effect-blacklight", source: tokenD });
}
```