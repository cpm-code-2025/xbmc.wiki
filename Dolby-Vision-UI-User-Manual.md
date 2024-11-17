Kodi Menu -> System -> Settings -> CoreELEC

Dolby Vision Section

* **Mode**
    * **On** (_Available if system supports DV_)
        * Kodi menu presented in DV from startup
        * if playing no DV content and not using VS10 upscale, then DV will be turned off and content played as per content type
    * **On Demand** (_Available if system supports DV_)
        * Kodi menu presented in SDR from startup
        * if playing DV content or using VS10 upscale, then DV turned on during playback
    * **Off**
        * DV Engine completely off - usage falls back to CE Kodi without DV

* **GUI max luminance in menus** (_Available if using Mode: On_)
    * Tune the maximum luminance of DV (or HDR if DV is set to Player Led (HDR)) in the Kodi menu

* **Type**
   * **Display Led (DV-Std)** (_Available if display support DV-Std [in this case RGB 8bit Tunnel]_)
        * Display Led DV - generally considered the best version DV processing split between box and display
   * **Player Led (DV-LL)** (_Available if display supports DV-LL_)
        * Player Led DV - DV processing all done on box
   * **Player Led (HDR)** (_Available if display supports HDR PQ_)
        * Player Led DV - DV processing all done on box, sent to display as HDR (Metadata change only actual pixel data is the same as DV-LL)
   * **VS10 Only**

* Dolby VSVDB (_Available in Mode:On or On Demand and not Type:VS10 Only_)

