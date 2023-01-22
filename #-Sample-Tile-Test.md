# Boss Music

Place this tile over the entrance to your boss room; then after being triggered by a token stepping on it, when the inevitable boss fight starts, it will start to play your perfect Total-Party-Kill soundtrack.

## Actions Required

picture here

* Actions here


<details><summary>Click to view Tile Template Instructions</summary>
<p>

To import this [[Tile Template]] into Foundry, copy it into a Notepad document and save it as a .JSON file.

```{
  "texture": {
    "src": null,
    "scaleX": 1,
    "scaleY": 1,
    "tint": null,
    "offsetX": 0,
    "offsetY": 0,
    "rotation": 0
  },
  "z": 100,
  "width": 100,
  "height": 100,
  "rotation": 0,
  "alpha": 1,
  "overhead": false,
  "roof": false,
  "occlusion": {
    "mode": 1,
    "alpha": 0,
    "radius": null
  },
  "video": {
    "loop": true,
    "autoplay": true,
    "volume": 0
  },
  "flags": {
    "monks-active-tiles": {
      "active": true,
      "record": false,
      "restriction": "all",
      "controlled": "all",
      "trigger": [
        "enter"
      ],
      "allowpaused": false,
      "usealpha": false,
      "pointer": false,
      "pertoken": false,
      "minrequired": 0,
      "chance": 100,
      "fileindex": 0,
      "actions": [
        {
          "action": "attribute",
          "data": {
            "entity": {
              "id": "token",
              "name": "Triggering Token"
            },
            "collection": "tokens",
            "attribute": "traits.languages.value",
            "value": "\"elvish\""
          },
          "id": "rLxeKipanIJl6hJB"
        },
        {
          "action": "exists",
          "data": {
            "entity": "",
            "collection": "tokens",
            "count": "> 0",
            "none": ""
          },
          "id": "eSKpRQnRYA0Cvw5L"
        },
        {
          "action": "chatmessage",
          "data": {
            "flavor": "",
            "text": "Test",
            "entity": "",
            "incharacter": false,
            "chatbubble": false,
            "for": "all",
            "language": ""
          },
          "id": "0egtZ1h9z9FYG2LY"
        }
      ],
      "files": []
    },
    "tagger": {
      "tags": ""
    },
    "perfect-vision": {
      "lighting": ""
    },
    "tile-scroll": {
      "enableScroll": false,
      "scrollDirection": 0,
      "enableRotate": false,
      "scrollSpeed": 1,
      "repeat": 1,
      "pivotx": 0.5,
      "pivoty": 0.5,
      "offsetx": 0,
      "offsety": 0
    },
    "exportSource": {
      "world": "crows-world",
      "system": "dnd5e",
      "coreVersion": "10.291",
      "systemVersion": "2.0.3"
    }
  },
  "hidden": false,
  "locked": false,
  "id": "Hw81uvT3PdcURq30",
  "name": "Language Filter",
  "visible": true,
  "img": null,
  "thumbnail": "modules/monks-active-tiles/img/cube.svg"
}
```

</p>
</details>
