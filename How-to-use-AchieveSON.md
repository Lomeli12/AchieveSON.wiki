This will be a quick overview on how to make achievements using AchieveSON. We'll focus on 3 things, making the basic skeleton, filling the skeleton with achievements, and adding localizations.

## How to make the basic achievement JSON

The achievement JSON, file only really needs 3 fields: a string field called _pageTitle_, another string field called _langZip_, and an array called _achievements_.

```json
{
  "pageTitle": "Example Achievements",
  "langZip": "exampleLang",
  "achievements": [
  ]
}
```

Just fill in the _pageTitle_ field for now, we'll fill in the rest as we go on.

## Writing an achievement

Achievements are also quite as easy to make. They require 4 string fields (_name_, _conditionType_, _params_, _itemIcon_) and 2 integer fields (_xPos_, _yPos_). If you want your achievement to require a previous achievement, you can also use the string field _parentAchievement_.

| Field Name 	    | Type  	| Description |
|---	            |---	|---    |
| id    	    | String  	| The achievement's id. This will be used for localization and when setting this achievement as the parent of another achievement. |
| conditionType     | String  	| The condition type that will unlock the achievement. Some types are specific while others have subtypes. * |
| params  	    | String  	| Parameters used by the condition type for unlocking the achievement. Most types require parameters of some type, such as what type of item will trigger an achievement, etc. * |
| itemIcon  	    | String  	| The item that will display for the achievement in the achievement GUI and the achievement notification. * |
| xPos  	    | Integer  	| The x position in the achievement GUI where the achievement icon will be rendered. Achievement pages start at (0, 0) and typically achievements are have a distance of 2 between them. |
| yPos  	    | Integer  	| The y position in the achievement GUI where the achievement icon will be rendered. Achievement pages start at (0, 0) and typically achievements are have a distance of 2 between them. |
| parentAchievement | String    | _(Optional)_ The id of the achievement that needs to be unlocked before the achievement can be unlocked. **An achievement with a parent must be placed AFTER it's parent. Otherwise it won't register it's parent.** |
* For more info on how to fill these in, see _[Conditions and Parameters](https://github.com/Lomeli12/AchieveSON/wiki/Conditions-and-Parameters)_.

Example of basic achievements

```json
"achievements": [
  {
    "id": "breakBlock",
    "conditionType": "block",
    "params": "break minecraft:grass meta=32767",
    "itemIcon": "minecraft:grass",
    "xPos": 0,
    "yPos": 0
  },
  {
    "id": "pickUpItem",
    "conditionType": "pickupitem",
    "params": "minecraft:dirt count=10",
    "itemIcon": "minecraft:dirt",
    "xPos": 2,
    "yPos": 0,
    "parentAchievement": "breakBlock"
  }
]
```

## Localization

Localizations are fairly basic. Each region's language has its own _.lang_ file that follows the IETF language code for its file, just replacing the "-" with "\_". So, for say American English, your file will be called _en_US.lang_, where as United Kingdom English is _en_UK.lang_.

Each localization for an achievement follows a format that should be familiar if you ever dealt with Minecraft localization.

```
# pageID = pageTitle with all spaces replaced with "-"s
achievement.<pageID>.<achievementID>=Localized Name
achievement.<pageID>.<achievementID>.desc=Localized Description
```
The Localized Name is the name that displays when the player unlocks the achievement and when the player hovers over the achievement in the achievement GUI. The Localized Description is description that displays when the player hovers over the achievement in the achievement GUI (if the achievement can/has been unlocked).

Once you've compiled all your localizations, just zip them all up into a zip file with no subfolders. In the JSON  file, fill in the _langZip_ field with the name of the zip file (.zip optional). Then keep the localization zip in the achievements folder alongside the achievement JSON file.

## Final code from tutorial

```json
{
  "pageTitle": "Example Achievements",
  "langZip": "exampleLang",
  "achievements": [
    {
      "id": "breakBlock",
      "conditionType": "block",
      "params": "break minecraft:grass meta=32767",
      "itemIcon": "minecraft:grass",
      "xPos": 0,
      "yPos": 0
    },
    {
      "id": "pickUpItem",
      "conditionType": "pickupitem",
      "params": "minecraft:dirt count=10",
      "itemIcon": "minecraft:dirt",
      "xPos": 2,
      "yPos": 0,
      "parentAchievement": "breakBlock"
    }
  ]
}
```