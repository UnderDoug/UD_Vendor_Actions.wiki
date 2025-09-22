# WIP #

## Introduction ##

This class is analogous to the base game's `GetInventoryActionEvent` and serves nearly the exact same function, extended to [[traders|Glossary#Trader]] ([[vendors|Glossary#Vendor]]).

Just like inventory actions, `UD_GetVendorActionsEvent` is responsible for assigning values to new [[vendor actions|UD_VendorAction]] via [[AddAction|UD_GetVendorActionsEvent#Methods]], and providing a somewhat curated list of them to [[UD_VendorAction.ShowVendorActionMenu|UD_VendorAction#Methods]].

This class inherits from [[I_UD_VendorActionEvent]], a base modded pooled event, from which it inherits most of its fields.

Not every member of the class will be shown here, as several of them are short enough that their operation is obvious or intended primarily for internal use.

## The Class ##
### Fields & Properties ###
<details>
  <summary><code>public Dictionary<string, UD_VendorAction> Actions;</code></summary>
  <table><tr><td>
    The <code>UD_VendorAction.Name</code> keyed actions table into which actions are collected and curated before being supplied to <code>UD_VendorAction.ShowVendorActionMenu</code>.
  </td></tr></table>
</details>

<details>
  <summary><code>public bool IncludeModernTradeOptions;</code></summary>
  <table><tr><td>
    Primarily used by [[UD_VendorActionHandler]] to include or exclude "Add to trade", this field is set <code>true</code> when <code>UD_GetVendorActionsEvent.Send</code> is called by the patched <code>TradeLine.HandleVendorActions</code> due to the base game's implementation doing the same thing. While currently redundant, its inclusion is to ensure it's easy to implement in the event that the base game's handling of vendor actions implements it.
  </td></tr></table>
</details>

<details>
  <summary><code>public GameObject Vendor;</code></summary>
  <table><tr><td>
    Inherited from <code>I_UD_VendorActionEvent</code>. This is the entity with whom the player is "engaged in trade". The event is fired on it to give individual vendors the opportunity to supply actions based on conditions they're best equipped to determine.<br/>
    <br/>
    An example from Tinkering Bytes is vendors with tinkering skills being able to offer tinkering services if they have the relevant tinkering skills.
  </td></tr></table>
</details>

<details>
  <summary><code>public GameObject Item;</code></summary>
  <table><tr><td>
    Inherited from <code>I_UD_VendorActionEvent</code>. This is the object around which the action is centred. This event is fired on it to give individual items the opportunity to supply actions based on conditions they're best equipped to determine.<br/>
    <br/>
    An example from Tinkering Bytes is for "Known Recipe" display only items, determining whether the player knows what they are to conditionally offer "Identify" or the appropriate tinkering service. This could also be handled by the vendor, but a proof-of-concept is good to have.
  </td></tr></table>
</details>

<details>
  <summary><code>public string Command;</code></summary>
  <table><tr><td>
    Inherited from <code>I_UD_VendorActionEvent</code>. This is the string value that will be sent in conjunction with [[UD_VendorActionEvent]] which, like the equivalent in inventory actions, can be conditionally responded to by handling entities to perform whatever the selected action is designed for.
  </td></tr></table>
</details>

<details>
  <summary><code>public TradeLine TradeLine;</code></summary>
  <table><tr><td>
    Inherited from <code>I_UD_VendorActionEvent</code>. In the context of this derivative, this is the <code>TradeLine</code> from which the event was fired.
  </td></tr></table>
</details>

### Methods ###
<details>
  <summary><code>public static void Send(TradeLine TradeLine, GameObject Vendor, GameObject Item, Dictionary<string, UD_VendorAction> Actions, bool IncludeModernTradeOptions = false)</code></summary>
  <table><tr><td>
    This method contains the logic for determining which entities should have <code>UD_VendorActionEvent</code> fired on them, setting up for staggered firing if flagged for, and telling the patched <code>TradeLine.HandleVendorActions</code> whether the trade UI should be closed between instances of action handling or after the action has, overall, been handled.
    <table>
      <tr>
        <th>Parameter</th>
        <th>Description</th>
      </tr>
      <tr>
        <td><code>TradeLine TradeLine</code></td>
        <td>The <code>TradeLine</code> from which the collection of vendor actions was initiated.</td>
      </tr>
      <tr>
        <td><code>GameObject Vendor</code></td>
        <td>The vendor from whom vendor actions should be collected, if available.</td>
      </tr>
      <tr>
        <td><code>GameObject Item</code></td>
        <td>The item from which vendor actions should be collected, if available.<br/>This is the same object as <code>TradeLine.context.data.go</code>.</td>
      </tr>
      <tr>
        <td><code>Dictionary<string, UD_VendorAction> Actions</code></td>
        <td>A pre-initialized actions table into which vendor actions can be collected.</td>
      </tr>
      <tr>
        <td><code>bool IncludeModernTradeOptions</code></td>
        <td>This is an ultimately unused parameter (always passed <code>true</code>.<br/> It is the condition by which "Add to trade" is included both base game, and by this mod.</td>
      </tr>
    </table>
    This event gets fired on the vendor, the item, and then <code>The.Player</code> in that order, unless any of the handling entities returns <code>false<code>, after which any subsequent handling is skipped.
  </td></tr></table>
</details>

<details>
  <summary><code>public bool AddAction(string Name, string Display = null, string Command = null, string PreferToHighlight = null, char Key = ' ', int Default = 0, int Priority = 0, int? DramsCost = null, bool FireOnVendor = true, bool FireOnItem = false, bool FireOnPlayer = false, GameObject FireOn = null, bool Override = false, bool ProcessAfterAwait = false, bool ProcessSecondAfterAwait = false, bool ClearAndSetUpTradeUI = false, bool Staggered = false, bool CloseTradeBeforeProcessingSecond = false, bool CloseTradeAfterProcessing = false)</code></summary>
  <table><tr><td>
    This method is the primary way through which vendor actions should be added to the actions table that the event is designed to accumulate. It has some boilerplate code that ensures an action is configured correctly if certain arguments passed to it would conflict.<br/>
    <br/>
    Its parameters and their purpose are nearly 1:1 with <code>UD_VendorAction</code>'s fields, since it serves as a way to "safely" initialize one and include it in the list.
    <table>
      <tr>
        <th>Parameter</th>
        <th>Description</th>
      </tr>
      <tr>
        <td><code>string Name</code></td>
        <td>The name of the actions, and the action's Key in the action table.</td>
      </tr>
      <tr>
        <td><code>string Display</code></td>
        <td>The action's display name, typically passed in lower-case.</td>
      </tr>
      <tr>
        <td><code>string Command</code></td>
        <td>The command to check for when handling <code>UD_VendorActionEvent</code>.<br/>The base game uses <code>"CmdVendorLook"</code> for <code>[l]ook</code>.<br/>TInkering Bytes uses <code>"CmdVendorRepairScaling"</code> for its alternate <code>[r]repair</code>.</td>
      </tr>
      <tr>
        <td><code>string PreferToHighlight</code></td>
        <td>A substring of <code>Display</code> to search first for an acceptable hotkey highlight.</td>
      </tr>
      <tr>
        <td><code>char Key</code></td>
        <td>Hotkey for the action, such as <code>'l'</code> for <code>[l]ook</code> or <code>'c'</code> for <code>re[c]harge</code>.</td>
      </tr>
      <tr>
        <td><code>int Default</code></td>
        <td>Determines which option is highlighted by default.<br/>The action with the highest <code>Default</code> will highlighted when the action menu opens.</td>
      </tr>
      <tr>
        <td><code>int Priority</code></td>
        <td>Determines the order that actions appear in the action menu.<br/>A higher value gets placed higher in the list.<br/>Actions with equal <code>Priority</code> values are sorted alphabetically by <code>Display</code></td>
      </tr>
      <tr>
        <td><code>int? DramsCost</code></td>
        <td>Simple way to pass around a cost in drams for the action.<br/>Not used throughout the mod, but <i>is</i> included in <code>UD_VendorActionEvent</code>.</td>
      </tr>
      <tr>
        <td><code>bool FireOnVendor</code></td>
        <td>Flags the vendor as a desired handler for this action's <code>UD_VendorActionEvent</code>.</td>
      </tr>
      <tr>
        <td><code>bool FireOnItem</code></td>
        <td>Flags the item as a desired handler for this action's <code>UD_VendorActionEvent</code>.</td>
      </tr>
      <tr>
        <td><code>bool FireOnPlayer</code></td>
        <td>Flags the player as a desired handler for this action's <code>UD_VendorActionEvent</code>.</td>
      </tr>
      <tr>
        <td><code>GameObject FireOn</code></td>
        <td>An arbitrarily passable handler for this action's <code>UD_VendorActionEvent</code>.<br/>This object need not be otherwise involved, and will get the first opportunity to handle the event.</td>
      </tr>
      <tr>
        <td><code>bool Override</code></td>
        <td>Flags this action to override any existing action with the same <code>Name</code>.<br/>To ensure yours is the named action, register <code>UD_VendorActionEvent</code> to be handled late.</td>
      </tr>
      <tr>
        <td><code>bool ProcessAfterAwait</code></td>
        <td>Flags the action as wanting to happen after <code>await</code> has finished.<br/>Set this <code>true</code> if your action requires the use of <code>async</code>.</td>
      </tr>
      <tr>
        <td><code>bool ProcessSecondAfterAwait</code></td>
        <td>Flags the action as wanting its second firing to happen after <code>await</code> has finished.<br/>Set this <code>true</code> if your action's second firing requires the use of <code>async</code>.</td>
      </tr>
      <tr>
        <td><code>bool ClearAndSetUpTradeUI</code></td>
        <td>Flags that the trade UI should be refreshed after the action is processed.<br/>Actions that affect the contents of the trade window should set this to <code>true</code></td>
      </tr>
      <tr>
        <td><code>bool Staggered</code></td>
        <td>Flags the action as requiring two firings of <code>UD_VendorActionEvent</code>.<br/><code>UD_VendorActionEvent</code> has a flag available to check which firing is currently occurring.<br/>Tinkering Bytes uses this flag for <code>UD_VendorDisassembly</code>.</td>
      </tr>
      <tr>
        <td><code>bool CloseTradeBeforeProcessingSecond</code></td>
        <td>Flags the action as wanting the trade window closed before a second firing of <code>UD_VendorActionEvent</code>.<br/>Tinkering Bytes uses this flag for <code>UD_VendorDisassembly</code>.</td>
      </tr>
      <tr>
        <td><code>bool CloseTradeAfterProcessing</code></td>
        <td>Flags the action as wanting the trade window closed once the action has finished being processed.</td>
      </tr>
    </table>
    In much the same way as inventory actions are collected by various <code>IPart</code>s in the base game by way of a similar method available for <code>GetInventoryActionsEvent</code>, this method is the best way to ensure that any vendor actions your part wants to make available are configured correctly when they're being added to the actions table.<br/>
    <br/>
    It's entirely possible to add them manually, but you have to be careful that you're not overwriting the entire list, and that you're setting <i>all</i> of your <code>UD_VendorAction</code>'s fields since it lacks a constructor and default values.<br/>
    <br/>
    If you're unsure, stick with this method. Both this mod's [[UD_VendorActionHandler]] and the handful of vendor action handlers utilised in Tinkering Bytes make broad use of this method's parameters and serve as good examples.
  </td></tr></table>
</details>