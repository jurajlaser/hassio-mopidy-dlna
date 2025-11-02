# Mopidy DLNA addon

This local addon provides Mopidy with the `mopidy-dlna` and `mopidy-tunein` plugins preinstalled so you can stream internet radio via DLNA to DLNA/UPnP clients.

## Installation (Home Assistant OS)
1. In your Home Assistant config share create a new folder `addons/local/mopidy-dlna/`.
2. Copy these files into that folder.
3. In Supervisor → Add-on Store → click ⋮ → Reload.
4. The new local addon **Mopidy DLNA** should appear under Local add-ons. Install it.
5. Recommended: Set the add-on to use **Host network** for reliable DLNA discovery.
6. Start the add-on and check logs for errors.
