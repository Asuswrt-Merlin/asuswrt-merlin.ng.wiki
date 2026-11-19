### About Asuswrt:

Asuswrt is a unified firmware developed by Asus for use in their routers.  The firmware was originally based on Tomato-RT/Tomato-USB, but has changed a lot since the original code fork.  Asus started using this firmware with the RT-N66U.

Most of the source code is available.  There are a few proprietary components and code portions that are closed source however.  In these cases, Asus includes binary versions versions of these files.  In the end, their GPL release includes everything needed to completely recompile a working firmware, with the same features as found in their firmware releases.  Note that due to these binary components, a GPL archive has to be developed for each specific router model, and cannot be reused for a different model.


### About Asuswrt-merlin

Asuswrt-merlin takes advantage of the fact that source code is available from Asus by building on top of it.  Asuswrt-merlin is the personal project of Eric Sauvageau, originally done for the RT-N66U, and eventually extended to support other flagship routers from Asus.

The general goal of this project is to provide an alternative to the original firmware, and remain in-sync with Asus's own development, so new features and bugfixes development by them can trickle down into Asuswrt-Merlin.  This means there are some very strict design guidelines behind this project:

1. **Stay as close as possible to the original firmware.**  By limiting the amount of sweeping changes made to the code, it means that updated code from Asus can be merged into Asuswrt-Merlin, gaining the improvements and fixes developed by Asus.

2. **The goal is to improve, not to replace the original firmware's functionality**  Projects like OpenWRT have existed for years, and benefit from those years of development to offer a lot of new features.  There is no point in reinventing the wheel - people looking for a completely different firmware with tons of advanced features should look at those excellent and well-established projects if it's available for their device.

3. **Priorities: Stability > performance > features.**  Fewer changes to the code means fewer chances that new bugs might be introduced.  A router firmware is the core of your home network.  It must be rock-stable above all.  And performance optimizations can have unexpected side-effect when dealing with things that aren't fully understood.

4. **Targeting the novice and average user.** Asuswrt is designed to target both the novice and the average users.  This project will aim at the same target userbase.  Thanks to Entware and user-scripts, many features not integrated in the firmware can be manually added or implemented.  There is also an entire ecosystem of third party scripts/addons that are available to use with Asuswrt-Merlin.  Many of these can be managed using the built-in AMTM tool, available through SSH.


### Model compatibility
Due to the large number of Asus routers available, only a few specific models are supported by Asuswrt-Merlin.  Some additional models are supported by other developers who maintain their own forked version of the firmware.  The main official fork is [Gnuton's](https://github.com/Asuswrt-Merlin/asuswrt-merlin.ng-gnuton), which focuses on supporting additional models without diverging too far from the main Asuswrt-Merlin code.
