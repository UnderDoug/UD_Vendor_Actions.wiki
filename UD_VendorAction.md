## Introduction ##

This class is analogous to the base game's `InventoryAction`s and serves nearly the exact same function, extended to [[traders|Glossary#Trader]] ([[vendors|Glossary#Vendor]]).

Just like inventory actions, a `UD_VendorAction` is assigned to primarily through [[UD_GetVendorActionsEvent]]'s [[AddAction|UD_GetVendorActionsEvent#Methods]] method.

Once collected and picked, a vendor action calls its [[Process|UD_VendorAction#Methods]] method, which fires [[UD_VendorActionEvent]]'s [[Check|UD_VendorActionEvent#Methods]] method for handling by various configurable entities.

How the action is handled is about as flexible as an inventory action, with only a couple of exceptions.

Not every member of the class will be shown here, as several of them are short enough that their operation is obvious, or intended primarily for internal use.

## The Class ##
### Fields & Properties ###
<details>
  <summary><code>public static UD_VendorAction CurrentAction;</code></summary>
  <table><tr><td>
    When there is a current action being processed, this static field stores that action. It's a way for other events to check things about the current action and respond appropriately.<br/>
    <br/>
    For example, something handling <code>GetDisplayNameEvent</code> could check <code>UD_VendorAction.CurrentAction?.Name == "Recharge"</code> and conditionally include or exclude certain components from the display name on that basis.
  </td></tr></table>
</details>

<details>
  <summary><code>private bool FirstProcessed;</code></summary>
  <table><tr><td>
    Vendor actions can be designated as requiring two firings of the stored command, including the option to specify whether the trade UI should be closed <i>between</i> those firings. This field is set to <code>true</code> once the event has been fired <i>successfully</i> once.<br/>
    </br>
    While <code>private</code>, <code>UD_VendorActionEvent</code> has a member flagging whether the current firing of the event is the second or first, so that handling parts can conditionally respond.
  </td></tr></table>
</details>

<details>
  <summary><code>public string Name;</code></summary>
  <table><tr><td>
    The name of the action, and the <code>Key</code> for the action's entry in the action table collected by <code>UD_GetVendorActionsEvent</code>. This is the means by which actions can be overridden during the collection process if there's functionality a prospective modder wants to perform instead.
  </td></tr></table>
</details>

<details>
  <summary><code>public char Key;</code></summary>
  <table><tr><td>
    The hotkey for the action in the resultant menu. Where possible, it'll be highlighted in the <code>Display</code> string; otherwise, it will be to the left in typical <code>[h] hotkey</code> style.
  </td></tr></table>
</details>

<details>
  <summary><code>public string Display;</code></summary>
  <table><tr><td>
    How the action will be displayed in the resultant menu, with some caveats. "Identify" with <code>'i'</code> as the <code>Key</code> will display as "identify" due to the first instance of <code>"I"</code> being replaced with the hotkey, which is lower case, and highlighted.
  </td></tr></table>
</details>

<details>
  <summary><code>public string Command;</code></summary>
  <table><tr><td>
    The command sent in conjunction with <code>UD_VendorActionEvent</code> for handling parts to check that they are responding to the correct action.
  </td></tr></table>
</details>

<details>
  <summary><code>public string PreferToHighlight;</code></summary>
  <table><tr><td>
    A substring of <code>Display</code> which can be optionally specified, and the resultant menu will try first to find an appropriate character to replace with the <code>Key</code>.<br/>
    <br/>
    Tinkering Bytes uses this field for tinkering modifications:<br/>
    When getting vendor actions for data disks, if the disk is for an item modification, the action has <code>"mod an item with tinkering"</code> assigned to <code>Display</code>, and <code>'T'</code> assigned to <code>Key</code>.<br/>
    This would show up in the menu as "mod an iTem with tinkering" if not for setting <code>PreferToHighlight</code> to <code>"tinkering"</code>.<br/>
    Set so, the result is the menu instead displaying "mod an item with Tinkering", where the "T" in "Tinkering" is the highlighted hotkey.
  </td></tr></table>
</details>

<details>
  <summary><code>public int Default;</code></summary>
  <table><tr><td>
    Used to determine which is the "selected by default" option in the resultant menu. Higher numbers supersede.
  </td></tr></table>
</details>

<details>
  <summary><code>public int Priority;</code></summary>
  <table><tr><td>
    How high up the list an action should be, where higher numbers indicate a higher position in the list. <code>[l]ook</code> is <code>Priority</code> 10.
  </td></tr></table>
</details>

<details>
  <summary><code>public int? DramsCost;</code></summary>
  <table><tr><td>
    A "simple" way of defining a drams cost that can be retrieved when <code>UD_VendorActionEvent</code> is fired. It started as a way to quickly test passing arguments to the event, but removing it seemed pointless.
  </td></tr></table>
</details>

<details>
  <summary><code>public bool FireOnVendor;</code></summary>
  <table><tr><td>
    This, and the following two flags, is used to determine which entity the action is supposed to be handled by. <code>UD_VendorAction.Process()</code> will always fire first on <code>GameObject FireOn</code> if assigned a non-null value, followed by, if their respective flag is true, the vendor, the item, and the player in that order.<br/>
    <br/>
    If multiple of these flags are set, then each indicated entity will get the opportunity to handle the event unless one of the prior handling entities returns false during their handling.
  </td></tr></table>
</details>

<details>
  <summary><code>public bool FireOnItem;</code></summary>
  <table><tr><td>
    Similar in function to <code>FireOnVendor</code>, above, this flag indicates that the item itself should handle the <code>UD_VendorActionEvent</code>. They aren't mutually exclusive; however, any unsuccessful handling of the event will preclude the latter entities from getting the opportunity.
  </td></tr></table>
</details>

<details>
  <summary><code>public bool FireOnPlayer;</code></summary>
  <table><tr><td>
    Similar to the above two flags, <code>FireOnVendor</code> and <code>FireOnItem</code>, this flag indicates that the player object should get to handle the <code>UD_VendorActionEvent</code>. They aren't mutually exclusive; however, any unsuccessful handling of the event will preclude the latter entities from getting the opportunity.
  </td></tr></table>
</details>

<details>
  <summary><code>public GameObject FireOn;</code></summary>
  <table><tr><td>
    An arbitrary entity that the action wants to have handle the <code>UD_VendorActionEvent</code>. If assigned, this entity is always fired on first. It needn't otherwise be part of the interaction at all, so steps should be taken to ensure that it's a valid target for handling the event (not a cached object).<br/>
    <br/>
    A use case for this is having whoever "owns" the given item handle the <code>UD_VendorActionEvent</code> by assigning <code>E.Item.InInventory</code> to it.
  </td></tr></table>
</details>

<details>
  <summary><code>public bool ProcessAfterAwait;</code></summary>
  <table><tr><td>
    The main method patched to divert to this mod's implementation of vendor actions, <code>TradeLine.HandleVendorActions</code>, is <code>async</code> and calls an <code>await</code> method via <code>APIDispatch.RunAndWaitAsync</code>.<br/>
    <br/>
    This is unfamiliar territory for me, so I've tread carefully and tried to mimic it as much as possible. Some of the base game's handling of vendor actions occurs once <code>await</code>ing has finished, so this flag, set to true, indicates that the action wants to be processed/handled <i>after</i> the <code>await</code> has finished.<br/>
    <br/>
    I believe that "doing an await" inside an already "doing" await is a great way to see your desktop, so I recommend setting this to true if your custom action requires handling that, itself, wants to <code>await</code>.<br/>
    <br/>
    The base game's "Add to trade" action requires this flag.
  </td></tr></table>
</details>

<details>
  <summary><code>public bool ProcessSecondAfterAwait;</code></summary>
  <table><tr><td>
    For an action that requires a second firing of <code>UD_VendorActionEvent</code>, this flag indicates that, irrespective of the first firing occurring during the <code>await</code>, the second one should occur once it has finished.<br/>
    <br/>
    Any action that fires its first time <i>after</i> will always fire its second time after too, if a second firing is flagged for.
  </td></tr></table>
</details>

<details>
  <summary><code>public bool ClearAndSetUpTradeUI;</code></summary>
  <table><tr><td>
    This flag indicates whether or not the active instance of <code>TradeScreen</code> should call <code>ClearAndSetupTradeUI()</code>. Actions that affect the contents of the trade UI ought to assign this true, so that each handling of an action gets a refreshed UI.<br/>
    <br/>
    The base game's "Identify" and "Repair" actions require this flag.
  </td></tr></table>
</details>

<details>
  <summary><code>public bool Staggered;</code></summary>
  <table><tr><td>
    Indicates whether or not an action should be fired twice when processed. The main purpose of this flag is to allow for the closure of the trade window "during" the handling of vendor actions, without the UI being manipulated while fired events are still being handled.<br/>
    <br/>
    Tinkering Bytes requires this flag for <code>UD_VendorDisassembly</code>:
    The "invoice" for disassembly is calculated and presented to the player during the <code>await</code>.<br/>
    If they accept, the trade window is closed and disassembly begins as a "joint" ongoing action between the player and the trader.<br/>
    If they don't (or can't) accept the invoice, then closure of the trade window and the second firing are cancelled.<br/>
  </td></tr></table>
</details>

<details>
  <summary><code>public bool CloseTradeBeforeProcessingSecond;</code></summary>
  <table><tr><td>
    This flag indicates that the trade window should be closed before the second firing of <code>UD_VendorActionEvent</code>.<br/>
    <br/>
    If for no other reason than to avoid jank. It is recommended (by LibrarianMage/Books, whose modding advice is invaluable) that this, or the flag below, be the only means by which the trade UI be manipulated when dealing with vendor actions.
  </td></tr></table>
</details>

<details>
  <summary><code>public bool CloseTradeAfterProcessing;</code></summary>
  <table><tr><td>
    This flag indicates that the trade window should be closed at the end of <code>UD_VendorActionEvent</code> being handled. If the chosen action has this flag set to true, the trade window will be closed once the action is processed, whether successfully handled or not.<br/>
    <br/>
    <code>UD_VendorActionEvent</code> has a method to cancel the closure of the trade UI if its closure should be conditional.<br/>
    <br/>
    If for no other reason than to avoid jank. It is recommended (by LibrarianMage/Books, whose modding advice is invaluable) that this, or the flag above, be the only means by which the trade UI be manipulated when dealing with vendor actions.
  </td></tr></table>
</details>

### Methods ###
<details>
  <summary><code>public bool Process(TradeLine TradeLine, GameObject Vendor, GameObject Item, GameObject Owner, out bool CloseTrade)</code></summary>
  <table><tr><td>
  This method contains the logic for determining which entities should have <code>UD_VendorActionEvent</code> fired on them, setting up for staggered firing if flagged for, and telling the patched <code>TradeLine.HandleVendorActions</code> whether the trade UI should be closed between instances of action handling or after the action has, overall, been handled.
  <table>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
    </tr>
    <tr>
      <td><code>TradeLine TradeLine</code></td>
      <td>The <code>TradeLine</code> for which the vendor actions are being handled.</td>
    </tr>
    <tr>
      <td><code>GameObject Vendor</code></td>
      <td>The vendor with whom the player is currently engaged in a trade.<br/>This could be a merchant, or a companion, or even a container.</td>
    </tr>
    <tr>
      <td><code>GameObject Item</code></td>
      <td>The item for which the vendor actions are being collected.<br/>This is the same object as <code>TradeLine.context.data.go</code>.</td>
    </tr>
    <tr>
      <td><code>GameObject Owner</code></td>
      <td>This is typically <code>Item.InInventory</code></td>
    </tr>
    <tr>
      <td><code>out bool CloseTrade</code></td>
      <td>Indicates whether or not the TradeScreen should be closed once control leaves the method.</td>
    </tr>
  </table>
  Returns <code>true</code> if any of the handling entities returns <code>false</code> while handling; <code>false</code> otherwise.<br/>
  <br/>
  A "stringy" event, <code>"VendorCommandActivating"</code>, is prepared which is fired on the <code>Owner</code>, and then each handling entity before that entity handles <code>UD_VendorActionEvent</code>.<br/>
  <br/>
  A given call will fire <code>UD_VendorActionEvent</code> on the indicated handling entities until one returns <code>false</code> during its handling of the event or until there aren't any left. There isn't currently a consequence one way or the other for this method's return value, but it's worth noting that if you look through the code the patch is contained in, the static member it assigns to is mislabeled <code>Success</code>.<br/>
  <br/>
  A note about <code>TradeLine</code>: This object contains some valuable members for more complex handling of <code>UD_VendorActionEvent</code>s and is worth becoming familiar with if you're trying to do something with objects or values that aren't directly provided by <code>UD_VendorAction</code> or <code>UD_VendorActionEvent</code>.
  </td></tr></table>
</details>

<details>
  <summary><code>public static UD_VendorAction ShowVendorActionMenu(Dictionary<string, UD_VendorAction> ActionTable, GameObject Item = null, string Intro = null, IComparer<UD_VendorAction> Comparer = null, bool MouseClick = false)</code></summary>
  <table><tr><td>
  The code for this method was taken largely 1:1 from the decompiled base game <code>ShowInventoryActionMenu</code>, altered only slightly to account for differences between the two systems.<br/>
  <br/>
  This method shows a UI element with a processed list of vendor actions that can be selected from for handling by various different involved entities.
  <table>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
    </tr>
    <tr>
      <td><code>Dictionary<string, UD_VendorAction> ActionTable</code></td>
      <td>An uprocessed dictionary containing <code>UD_VendorAction.Name</code> keyed vendor actions.</td>
    </tr>
    <tr>
      <td><code>GameObject Item</code></td>
      <td>The item for which the vendor actions are being listed and picked.</td>
    </tr>
    <tr>
      <td><code>string Intro</code></td>
      <td>A short blurb appearing before the list of vendor actions.</td>
    </tr>
    <tr>
      <td><code>IComparer<UD_VendorAction> Comparer</code></td>
      <td>The <code>IComparer</code> by which the final list will be sorted.</td>
    </tr>
    <tr>
      <td><code>bool MouseClick</code></td>
      <td>Currently unimplemented<br/>Passed true if the <code>TradeLine</code> showing the menu was clicked.</td>
    </tr>
  </table>
  Returns the selected <code>UD_VendorAction</code> if one was picked; <code>null</code> otherwise.<br/>
  <br/>
  The supplied dictionary is sorted, then separate lists of hotkeys, display names, etc, are filled out. Display names are altered to include their hotkey where possible, then <code>Popup.PickOption</code> is called with relevant arguments passed.
  </td></tr></table>
</details>

<details>
  <summary><code>public static bool ItemIsTradeUIDisplayOnly(GameObject Item)</code></summary>
  <table><tr><td>
  This method, very simply, checks an item for being the special case of [[display only|UD_TradeUI_DisplayItem]].
  <table>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
    </tr>
    <tr>
      <td><code>GameObject Item</code></td>
      <td>The item being checked.</td>
    </tr>
  </table>
  Returns <code>true</code> if the object is only for display; <code>false</code> otherwise.<br/>
  <br/>
  The purpose of a "display only" item is to convey information to the player, or provide a UI element for the player to engage with a vendor action that doesn't explicitly involve an item or which involves an item yet to be selected or possibly yet even to exist.<br/>
  <br/>
  An item that is "display only" is blocked, by way of a couple of patches throughout this mod, from being traded at all. It can't be "added to trade", and the "number included" is locked to 0, and it doesn't show a price at all. Furthermore, its "left-click functionality" is replaced with its "right-click functionality", resulting in most means of interacting with it either doing nothing or bringing up the vendor action menu.<br/>
  <br/>
  "Items" of this nature are typically "not real" and should only exist for the duration of trade. 
  </td></tr></table>
</details>