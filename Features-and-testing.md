 When      | Where                | What
-----------|----------------------|---------
2015-04-11 | Window -> Hyperlinks | URLs: hilighting and opening, changing regex, translation (e.g. Spotify), ...
2015-04-11 | Window -> Behaviour  | Tray icon: single click, change icon, on start, menu ...
2015-04-11 | Window -> Colours    | Whole window transparency
2015-04-11 | Session              | Sessions from file: save/load.  *Very* dodgy if you have both types of sessions
2015-04-11 | alt+space menu       | Always on top toggle, urls submenu
2015-04-11 | Config dialog        | Keygen and Agent launching
2015-04-11 | Agent                | Persist keys, start with Windows, confirm key usage, ...

Things that haven't been tested since 2014:
 * adb
 * cygterm
 * serial
 * logging
 * 4690 key support, alt_metabit, rightaltkey
 * scrollback lines at a time
 * sessions from file, properly
 * plink, pscp, and other non-bundled tools
 * Autoreconnect on unsuspend; probably totally castrated by the lack of connect error ignoring
 * unix
 * mouse_is_xterm == 2 ?
 * flashing changes
 * sk_getport ?
 * sk_localproxy_* ?

Things that have been removed:
 * 2015: Ignoring connect error: Too buggy for non-ssh, and too contentious for printing errors for ssh
 * 2015: Paste timing may have gone / pastedelay.  Upstream keep gutting the area and may have fixed the problem; need to test.
