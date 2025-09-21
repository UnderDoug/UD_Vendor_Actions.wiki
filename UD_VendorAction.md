### WIP ###

This class is analogous with the base game's `InventoryAction`s and serves nearly the exact same function.

It has the following members:

<details>
  <summary><code>public static UD_VendorAction CurrentAction;</code></summary>
  When there is a current action being processed, this static field stores that action. It's a way for other events to check things about the current action and respond appropriately. For example, something handling <code>GetDisplayNameEvent</code> could check <code>UD_VendorAction.CurrentAction?.Name == "Recharge"</code> and conditionally include or exclude certain components from the display name on that basis.
</details>

<details>
  <summary><code>private bool FirstProcessed;</code></summary>
  Vendor actions can be designated as requiring two firings of the stored command, including the option to specify whether the trade UI should be closed <i>between</i> those firings. This field is set to <code>true</code> once the event has been fired <i>successfully</i> once. While <code>private</code>, <code>UD_VendorActionEvent</code> has a member flagging whether the current firing of the event is the second or first, so that handling parts can conditionally respond.
</details>

<details>
  <summary><code>public string Name;</code></summary>
  The name of the action, and the <code>Key</code> for the action's entry in the action table collected by <code>UD_GetVendorActionsEvent</code>. This is the means by which actions can be overridden during the collection process if there's functionality a prospective modder wants to perform instead.
</details>

<details>
  <summary><code>public char Key;</code></summary>
  The hotkey for the action in the resultant menu. Where possible, it'll be highlighted in the <code>Display</code> string; otherwise, it will be to the left in typical <code>[h] hotkey</code> style.
</details>

<details>
  <summary><code>public string Display;</code></summary>
  How the action will be displayed in the resultant menu, with some caveats. "Identify" with <code>'i'</code> as the <code>Key</code> will display as "identify" due to the first instance of <code>"I"</code> being replaced with the hotkey, which is lower case, and highlighted.
</details>

<details>
  <summary><code>public string Command;</code></summary>
  The command sent in conjunction with <code>UD_VendorActionEvent</code> for handling parts to check that they are responding to the correct action.
</details>

<details>
  <summary><code>public string PreferToHighlight;</code></summary>
  A substring of <code>Display</code> which can be optionally specified, and the resultant menu will try first to find an appropriate character to replace with the <code>Key</code>. An example from Tinkering Bytes: when getting vendor actions for data disks, if the disk is for an item modification, the actions menu <code>Display`s "mod an item with tinkering" for which the <code>Key</code> is <code>T</code>. This would show up in the menu as "mod an iTem with tinkering" if not for setting <code>PreferToHighlight</code> to <code>"tinkering"</code>. Set so, the result is instead "mod an item with Tinkering", where the "T" in "Tinkering" is the highlighted hotkey.
</details>

<details>
  <summary><code>public int Default;</code></summary>
  Used to determine which is the "selected by default" option in the resultant menu. Higher numbers supersede.
</details>

<details>
  <summary><code>public int Priority;</code></summary>
  TODO
</details>

<details>
  <summary><code>public int? DramsCost;</code></summary>
  TODO
</details>

<details>
  <summary><code>public bool FireOnVendor;</code></summary>
  TODO
</details>

<details>
  <summary><code>public bool FireOnItem;</code></summary>
  TODO
</details>

<details>
  <summary><code>public bool FireOnPlayer;</code></summary>
  TODO
</details>

<details>
  <summary><code>public GameObject FireOn;</code></summary>
  TODO
</details>

<details>
  <summary><code>public bool ProcessAfterAwait;</code></summary>
  TODO
</details>

<details>
  <summary><code>public bool ProcessSecondAfterAwait;</code></summary>
  TODO
</details>

<details>
  <summary><code>public bool ClearAndSetUpTradeUI;</code></summary>
  TODO
</details>

<details>
  <summary><code>public bool Staggered;</code></summary>
  TODO
</details>

<details>
  <summary><code>public bool CloseTradeBeforeProcessingSecond;</code></summary>
  TODO
</details>

<details>
  <summary><code>public bool CloseTradeAfterProcessing;</code></summary>
  TODO
</details>