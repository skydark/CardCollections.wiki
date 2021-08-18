This page describes the data structure of the embed card collection "mcmobs". Custom card collections should follow the same structure but replace `mcmobs` to your card collection id.

## Data Pack

Data pack defines:
- `dimensions` of card collection: "rarity" / "faction" / "category" / "variant"
- `cards` of card collection: "bat" / "cat" / ...
- `card` definition: `bat` has dimensions `rarity = 1`, `faction = 1`, `category = 1`, `variant = 1`; `bat` has weight `7` when randomly generate a card from a gacha.

### File Structure of Data Pack

Please refer <https://minecraft.fandom.com/wiki/Data_Pack> about how to create a data pack.

```
DataPack.zip
|- pack.mcmeta
|- pack.png
|- data
  |- mcmobs
     |- card_collections
        |- main.json
        |- bat.json, cat.json, ...
```

### Card Collection Definition

Card collection data is defined in the json file [main.json](https://raw.githubusercontent.com/skydark/CardCollections/master/src/main/resources/data/mcmobs/card_collections/main.json). See comments inline:

```javascript
{
  "dimensions": {   // all dimension ids that can be used to define / filter cards
    "rarity": 5,    // we totally have 5 different rarities, which valued from 1 to 5
    "faction": 4,
    "category": 3,
    "variant": 2
  },
  "color_filter": "rarity",    // the gacha / card will be colored based on its "rarity" value
  "colors": [                  // hex color values for each rarity (totally 5 defined above)
    15658734,                  // for example, 15658734 = #EEEEEE
    1097968,
    10490353,
    15790096,
    15740944
  ]
}
```

### Card Definition

Card is defined by json file named by its id. See [bat.json](https://raw.githubusercontent.com/skydark/CardCollections/master/src/main/resources/data/mcmobs/card_collections/bat.json) for reference.

```javascript
{
  "dimensions": {
    "rarity": 1,
    "faction": 1,
    "category": 1,
    "variant": 1
  },
  "weight": 7
}
```

## Resource Pack

### File Structure of Resource Pack

Please refer <https://minecraft.fandom.com/wiki/Resource_Pack> about how to create a resource pack.

```
ResourcePack.zip
|- pack.mcmeta
|- pack.png
|- assets
  |- mcmobs
     |- lang
     |  |- en-us.json, ...
     |- textures
        |- card
           |- *.png
```

### Language File ([en-us.json](https://raw.githubusercontent.com/skydark/CardCollections/master/src/main/resources/assets/mcmobs/lang/en_us.json))

Please refer <https://mcforge.readthedocs.io/en/latest/concepts/internationalization/> about general lang json format.

Card collection keys:

- `card_collections.mcmobs.name`: card collection name
- `card_collections.mcmobs.author`
- `card_collections.mcmobs.description`

Card collection dimensions (example dimension id `category`):

- `card_collections.mcmobs.m_category`: the display name
- `card_collections.mcmobs.m_category_1`: shown as the "category" value (here it is "Passive") of cards which have "category" value 1.
- ...

Card keys (example card id `bat`):

- `card.mcmobs.bat.name`: card name
- `card.mcmobs.bat.desc`: card description

### Textures

Texture paths: `assets/mcmobs/textures/card/<card_id>.png`
- Should be a square, otherwise it will be stretched.
- Suggest to have a width that divisible by 16 for performance optimization, like 256x256 or 512x512.

