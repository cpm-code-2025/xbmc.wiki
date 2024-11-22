WIP - document the journey and overall purpose.

***

As of Nov 2024 exactly one year after picking up up a NAS (to house by BluRay collection) and trying to get a solution for DV playback it feels like I have arrived at a workable suitable solution and therefore stopping development for now (barring literal show stoppers)

***

Wishlist / Known issues:

Kodi HDR content Subtitle/Menu luminance control 
 - remove existing logic, need to apply on a per control basis, not across the whole OSD
 - Menus etc. can stay low
 - Subtitles should follow intent
   - Reverse RPU adjust in Display Led?
 - estimate 3-6 weeks

~~VS10 Engine (dynamic on and off from OSD / keyboard control etc.)~~ (**complete will be in next release**)
 - ~~may have issue with stability.~~
 - ~~estimate 2-6 days (depends what issues happen)~~

Audio Sync issues (minor out of sync on skipping)
 - CE Team (Portisch) actively looking as @ Nov 2024 for a solution.

Certain DV tracks causing the OSD display to be completely black.
 - Can workaround some with a v2 VSVDB, but other cannot - extremely limited and not a show-stopper.
 - This issue has come and gone so feels like timing based, so likely not fixable unless lucky.

Expose Data to Skins as Strings, when some are better being Bool or Integer (or maybe both)
 - estimate 1 day

~~Refactor to bypass process info layer and directly write to Data Core Cache (one less lock) and write, read is typically already from Data Core Cache~~ (**complete will be in next release**)
 - ~~estimate 1 day~~

