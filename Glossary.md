Terms used throughout the wiki that might have a specific meaning in this context.

### Trader ###
The `GameObject` with which the player is "engaged in trade". It will be the object assigned to `TradeScreen.Trader` for the duration of the trade, as well as the conversation part `Trade`'s `Trader` field. The base game's `StartTradeEvent` also has a `Trader` field, as does [[UD_EndTradeEvent]], which is added by this mod.

A trader is referred to as a [[vendor|Glossary#Vendor]] in all of the base game methods that handle actions revolving around them, thus its use in this mod's nomenclature. "Vendor" and "trader" are, for all intents and purposes, interchangeable.

### Vendor ###
The `GameObject` from which the player is having actions performed on their behalf. It will be the object assigned to [[UD_VendorActionEvent]]'s `Vendor` field, and is typically how this mod refers to that entity.

A vendor is referred to as a [[trader|Glossary#Trader]] in all the base game events that include them, as well as throughout the trade UI code, with the only exception being the methods revolving around handling actions. "Trader" and "vendor" are, for all intents and purposes, interchangeable.