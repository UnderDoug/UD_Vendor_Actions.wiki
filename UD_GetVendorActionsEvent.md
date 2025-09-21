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