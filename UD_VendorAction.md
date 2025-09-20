### WIP ###

This class is analogous with the base game's `InventoryAction`s and serves nearly the exact same function.

It has the following members:

### `public static UD_VendorAction CurrentAction;` ###
When there is a current action being processed, this static field stores that action. It's a way for other events to check things about the current action and respond appropriately. For example, something handling `GetDisplayNameEvent` could check `UD_VendorAction.CurrentAction?.Name == "Recharge"` and conditionally include or exclude certain components from the display name on that basis.

### `private bool FirstProcessed;` ###
Vendor actions can be designated as requiring two firings of the stored command, including the option to specify whether the trade UI should be closed _between_ those firings. This field is set to `true` once the event has been fired _successfully_ once. While `private`, `UD_VendorActionEvent` has a member flagging whether the current firing of the event is the second or first, so that handling parts can conditionally respond.

### `public string Name;` ###
The name of the action, and the `Key` for the action's entry in the action table collected by `UD_GetVendorActionsEvent`. This is the means by which actions can be overridden during the collection process if there's functionality a prospective modder wants to perform instead.

### `public char Key;` ###
The hotkey for the action in the resultant menu. Where possible, it'll be highlighted in the `Display` string; otherwise, it will be to the left in typical `[h] hotkey` style.

### `public string Display;` ###
How the action will be displayed in the resultant menu, with some caveats. "Identify" with `'i'` as the `Key` will display as `"identify"` due to the first instance of `"I"` being replaced with the hotkey, which is lower case, and highlighted.

### `public string Command;` ###
The command sent in conjunction with `UD_VendorActionEvent` for handling parts to check that they are responding to the correct action.

### `public string PreferToHighlight;` ###
A substring of `Display` which can be optionally specified, and the resultant menu will try first to find an appropriate character to replace with the `Key`. An example from Tinkering Bytes: when getting vendor actions for data disks, if the disk is for an item modification, the actions menu `Display`s "mod an item with tinkering" for which the `Key` is `T`. This would show up in the menu as "mod an iTem with tinkering" if not for setting `PreferToHighlight` to `"tinkering"`. Set so, the result is instead "mod an item with Tinkering", where the "T" in "Tinkering" is the highlighted hotkey.

### `public int Default;` ###
Used to determine which is the "selected by default" option in the resultant menu. Higher numbers supersede.

### `public int Priority;` ###

### `public int? DramsCost;` ###

### `public bool FireOnVendor;` ###

### `public bool FireOnItem;` ###

### `public bool FireOnPlayer;` ###

### `public GameObject FireOn;` ###

### `public bool ProcessAfterAwait;` ###

### `public bool ProcessSecondAfterAwait;` ###

### `public bool ClearAndSetUpTradeUI;` ###

### `public bool Staggered;` ###

### `public bool CloseTradeBeforeProcessingSecond;` ###

### `public bool CloseTradeAfterProcessing;` ###