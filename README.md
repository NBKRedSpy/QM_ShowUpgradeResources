# Quasimorph Show Needed Upgrade Resources

![thumbnail icon](media/thumbnail.png)

Ever been in the dungeon and trying to remember if a resource is still needed for Magnum upgrades, but don't want to hover every single item?

This mod adds a green arrow to the item's icon, and changes the "needed" to show the delta of the amount needed.

The extra "needed" text shows the delta for the needed resources.  See the [Needed Extra Info](#needed-extra-info) section below.

# Needed Extra Info:
This shows the +/- delta for a needed resource. Can be disabled in the config.

![Need Resources](./media/delta-need-resources.png)

![Need Resources](./media/delta-extra-resources.png)


This allows the user to quickly see how much of a resource is still needed or the over supply without having to do the math for every item.

For example, when looking at the magnum upgrades to determine if an item should be held onto until a more important upgrade is purchased.

The text format is (Still Needed Amount) Inventory Count / All upgrades needed count

|Text|Notes|Color|
|---:|---|---|
|(-1) 5/6|Needs one more|White|
|(0) 5/5|No surplus|Green|
|(+3) 9/6|Has four more than required|Green|


# Arrow Display Logic
When in a raid, the green arrow will displayed for resources that need an upgrade *and* there is not enough already in the ship's cargo.
This does not change when an item is picked up.

When on the space ship, the green arrow will always show if a future upgrade needs the resource.

# Change Log                                                                                 
See [CHANGELOG.md](https://github.com/NBKRedSpy/QM_ShowUpgradeResources/blob/main/CHANGELOG.md)

# Support
If you enjoy my mods and want to buy me a coffee, check out my [Ko-Fi](https://ko-fi.com/nbkredspy71915) page.
Thanks!

# Source Code
Source code is available on GitHub at https://github.com/NBKRedSpy/QM_ShowUpgradeResources

