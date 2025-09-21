### WIP ###

This class is analogous with the base game's `InventoryAction`s and serves nearly the exact same function.

It has the following members:

<details id="DramsCost">
  <summary><code>public static UD_VendorAction CurrentAction;</code></summary>
  <table><tr><td>
    When there is a current action being processed, this static field stores that action. It's a way for other events to check things about the current action and respond appropriately.<br/>
    <br/>
    For example, something handling <code>GetDisplayNameEvent</code> could check <code>UD_VendorAction.CurrentAction?.Name == "Recharge"</code> and conditionally include or exclude certain components from the display name on that basis.
  </td></tr></table>
</details>

<details id="DramsCost">
  <summary><code>private bool FirstProcessed;</code></summary>
  <table><tr><td>
    Vendor actions can be designated as requiring two firings of the stored command, including the option to specify whether the trade UI should be closed <i>between</i> those firings. This field is set to <code>true</code> once the event has been fired <i>successfully</i> once.<br/>
    </br>
    While <code>private</code>, <code>UD_VendorActionEvent</code> has a member flagging whether the current firing of the event is the second or first, so that handling parts can conditionally respond.
  </td></tr></table>
</details>

<details id="DramsCost">
  <summary><code>public string Name;</code></summary>
  <table><tr><td>
    The name of the action, and the <code>Key</code> for the action's entry in the action table collected by <code>UD_GetVendorActionsEvent</code>. This is the means by which actions can be overridden during the collection process if there's functionality a prospective modder wants to perform instead.
  </td></tr></table>
</details>

<details id="DramsCost">
  <summary><code>public char Key;</code></summary>
  <table><tr><td>
    The hotkey for the action in the resultant menu. Where possible, it'll be highlighted in the <code>Display</code> string; otherwise, it will be to the left in typical <code>[h] hotkey</code> style.
  </td></tr></table>
</details>

<details id="DramsCost">
  <summary><code>public string Display;</code></summary>
  <table><tr><td>
    How the action will be displayed in the resultant menu, with some caveats. "Identify" with <code>'i'</code> as the <code>Key</code> will display as "identify" due to the first instance of <code>"I"</code> being replaced with the hotkey, which is lower case, and highlighted.
  </td></tr></table>
</details>

<details id="DramsCost">
  <summary><code>public string Command;</code></summary>
  <table><tr><td>
    The command sent in conjunction with <code>UD_VendorActionEvent</code> for handling parts to check that they are responding to the correct action.
  </td></tr></table>
</details>

<details id="DramsCost">
  <summary><code>public string PreferToHighlight;</code></summary>
  <table><tr><td>
    A substring of <code>Display</code> which can be optionally specified, and the resultant menu will try first to find an appropriate character to replace with the <code>Key</code>. An example from Tinkering Bytes: when getting vendor actions for data disks, if the disk is for an item modification, the actions menu <code>Display`s "mod an item with tinkering" for which the <code>Key</code> is <code>T</code>. This would show up in the menu as "mod an iTem with tinkering" if not for setting <code>PreferToHighlight</code> to <code>"tinkering"</code>. Set so, the result is instead "mod an item with Tinkering", where the "T" in "Tinkering" is the highlighted hotkey.
  </td></tr></table>
</details>

<details id="DramsCost">
  <summary><code>public int Default;</code></summary>
  <table><tr><td>
    Used to determine which is the "selected by default" option in the resultant menu. Higher numbers supersede.
  </td></tr></table>
</details>

<details id="DramsCost">
  <summary><code>public int Priority;</code></summary>
  <table><tr><td>
    How high up the list an action should be, where higher numbers indicate a higher position in the list. <code>[l]ook</code> is <code>Priority</code> 10.
  </td></tr></table>
</details>

<details id="DramsCost">
  <summary><code>public int? DramsCost;</code></summary>
  <table><tr><td>
    A "simple" way of defining a drams cost that can be retrieved when <code>UD_VendorActionEvent</code> is fired. It started as a way to quickly test passing arguments to the event, but removing it seemed pointless.
  </td></tr></table>
</details>

<details id="FireOnVendor">
  <summary><code>public bool FireOnVendor;</code></summary>
  <table><tr><td>
    This, and the following two flags, is used to determine which entity the action is supposed to be handled by. <code>UD_VendorAction.Process()</code> will always fire first on <code>GameObject FireOn</code> if assigned a non-null value, followed by, if their respective flag is true, the vendor, the item, and the player in that order. If multiple of these flags are set, then any successful handling of the <code>UD_VendorActionEvent</code> will prevent the subsequent firings.
  </td></tr></table>
</details>

<details id="FireOnItem">
  <summary><code>public bool FireOnItem;</code></summary>
  <table><tr><td>
    Similar in function to <code>FireOnVendor</code>, above, this flag indicates that the item itself should handle the <code>UD_VendorActionEvent</code>. They aren't mutually exclusive; however, any successful handling of the event will preclude the latter entities from getting the opportunity.
  </td></tr></table>
</details>

<details id="FireOnPlayer">
  <summary><code>public bool FireOnPlayer;</code></summary>
  <table><tr><td>
    Similar to the above two flags, <code>FireOnVendor</code> and <code>FireOnItem</code>, this flag indicates that the player object should get to handle the <code>UD_VendorActionEvent</code>. They aren't mutually exclusive; however, any successful handling of the event will preclude the latter entities from getting the opportunity.
  </td></tr></table>
</details>

<details id="FireOn">
  <summary><code>public GameObject FireOn;</code></summary>
  <table><tr><td>
    An arbitrary entity that the action wants to have handle the <code>UD_VendorActionEvent</code>. If assigned, this entity is always fired on first. It needn't otherwise be part of the interaction at all, so steps should be taken to ensure that it's a valid target for handling the event (not a cached object).<br/>
    <br/>
    A use case for this is having whoever "owns" the given item handle the <code>UD_VendorActionEvent</code> by assigning <code>E.Item.InInventory</code> to it.
  </td></tr></table>
</details>

<details id="ProcessAfterAwait">
  <summary><code>public bool ProcessAfterAwait;</code></summary>
  <table><tr><td>
    The main method patched to divert to this mod's implementation of vendor actions, <code>TradeLine.HandleVendorActions</code>, is <code>async</code> and calls an <code>await</code> method via <code>APIDispatch.RunAndWaitAsync</code>. This is unfamiliar territory for me, so I've tread carefully and tried to mimic it as much as possible. Some of the base game's handling of vendor actions occurs once <code>await</code>ing has finished, so this flag, set to true, indicates that the action wants to be processed/handled <i>after</i> the <code>await</code> has finished.<br/>
    <br/>
    I believe that "doing an await" inside an already "doing" await is a great way to see your desktop, so I recommend setting this to true if your custom action requires handling that, itself, wants to <code>await</code>.
  </td></tr></table>
</details>

<details id="ProcessSecondAfterAwait">
  <summary><code>public bool ProcessSecondAfterAwait;</code></summary>
  <table><tr><td>
    TODO
  </td></tr></table>
</details>

<details id="ClearAndSetUpTradeUI">
  <summary><code>public bool ClearAndSetUpTradeUI;</code></summary>
  <table><tr><td>
    TODO
  </td></tr></table>
</details>

<details id="Staggered">
  <summary><code>public bool Staggered;</code></summary>
  <table><tr><td>
    TODO
  </td></tr></table>
</details>

<details id="CloseTradeBeforeProcessingSecond">
  <summary><code>public bool CloseTradeBeforeProcessingSecond;</code></summary>
  <table><tr><td>
    TODO
  </td></tr></table>
</details>

<details id="CloseTradeAfterProcessing">
  <summary><code>public bool CloseTradeAfterProcessing;</code></summary>
  <table><tr><td>
    TODO
  </td></tr></table>
</details>