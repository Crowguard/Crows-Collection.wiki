```js
const on = {dim: 30, bright: 15, animation: {type: "flame", speed: 1, intensity: 1}, color: "#8000ff"};
const light = token.document.light.dim === on.dim ? {dim: 0, bright: 0} : on;
await token.document.update({light});

// The Tag inside the quotation marks here needs to match the Tag on the scene.
const textTile = Tagger.getByTag("Text Tile");

if(Sequencer.EffectManager.getEffects({name: "Hidden Text", object: token}).length > 0) return Sequencer.EffectManager.endEffects({name: "Hidden Text", object: token});

new Sequence()
	.effect()
		.name("Hidden Text")    
		.file("jb2a.fog_cloud.01.white", true)
		.atLocation(token)
		.persist(true)
		.attachTo(token)
		.belowTokens(true)
		.mask(textTile)
		.size({ width: 20, height: 30})
		.tint("#ff0000")
		.size(12, { gridUnits: true })
.play();
```