# prince-of-persia: what others have published

One line per lead: what it is, where it is (a link), when it was checked, and its status
(`new` / `tried, worked` / `tried, did not work` / `not for us`). Only /gr edits this file.

Last swept: 2026-11-29 (CHECK-IN, by /gr in /lanes:fullscan); first FULL pass 2026-11-21. The project name does not say which game, so the PC titles are covered; most VR groundwork: Sands of Time, then Two Thrones, then PoP 2008 and Forgotten Sands. PCGamingWiki refused the reader (403). Every web line is `[reported]`: it is what a published page says, not something we measured.

## Series facts
- Sands of Time Remake: cancelled January 2026 (Ubisoft restructuring) - https://www.vice.com/en/article/what-happened-to-the-prince-of-persia-sands-of-time-remake/ - checked 2026-11-21 - new - [reported]
- Sands of Time / Warrior Within / Two Thrones (Jade engine): physics, animation and audio break above 60 FPS (Warrior Within: cap 59); StarForce on disc copies fails on modern Windows; GOG Sands of Time is 60 FPS by default and got a wrapper with FOV and ultrawide on 2026-08-18 - https://www.pcgamingwiki.com/wiki/Prince_of_Persia:_The_Sands_of_Time - checked 2026-11-21 - new - [reported]
- PoP 2008: Scimitar engine, resolution and aspect in the registry; Forgotten Sands: Anvil, no FOV fix listed - https://www.pcgamingwiki.com/wiki/Prince_of_Persia_(2008) - checked 2026-11-21 - new - [reported]
- The Jade, Scimitar and Anvil titles are 32-bit D3D9 - [hypothesis]
- The Lost Crown: Unity 2021, IL2CPP, Denuvo + VMProtect + Ubisoft Connect, Luma mod support - https://www.pcgamingwiki.com/wiki/Prince_of_Persia:_The_Lost_Crown - checked 2026-11-21 - new - [reported]

## Stereo and VR
- HelixMod Sands of Time 3D Vision fix (masterotaku, 2018, GOG; DX9 wrapper + ps2wide widescreen; fog, bloom, water stereo-correct; HUD depth hotkeys) - https://helixmod.blogspot.com/2018/06/prince-of-persia-sands-of-time.html - checked 2026-11-21 - new - [reported]
- HelixMod Two Thrones fix (masterotaku, 2018; pop3.exe must be unpacked; shadows and blur fixed); a Warrior Within fix "in progress" - https://helixmod.blogspot.com/2018/06/prince-of-persia-two-thrones.html - checked 2026-11-21 - new - [reported]
- HelixMod PoP 2008 fix (Chiz, 2012; UI depth, skybox; lens flare still wrong) - https://helixmod.blogspot.com/2012/03/prince-of-persia-2008-written-by-chiz.html - checked 2026-11-21 - new - [reported]
- HelixMod Forgotten Sands fix (Chiz, 2012) - https://helixmod.blogspot.com/2012/03/prince-of-persia-2010-forgotten-sands.html - checked 2026-11-21 - new - [reported]
- Lost Crown candidates: UnityVRMod (Mono and IL2CPP, Unity 5.6+) - https://github.com/kidonaru/UnityVRMod - and UUVR (via Rai Pal) - https://github.com/Raicuparta/uuvr - checked 2026-11-21 - new - [reported]; Denuvo and the 2.5D side view make it a weak VR candidate [hypothesis]

## Camera, FOV, wrappers
- Steam trilogy guide (2020): ASI loader, nemesis2000 widescreen, UPX unpack, ReShade, dgVoodoo2 to DX11 - https://steamcommunity.com/app/13600/discussions/0/2944746708981268971 - checked 2026-11-21 - new - [reported]; dgVoodoo2 to DX11 opens the door to Geo-11 / 3Dmigoto [hypothesis]
- Sands of Time FOV fix (WSGF) - https://community.pcgamingwiki.com/files/file/1472-prince-of-persia-sands-of-time-fov-fix/ - checked 2026-11-21 - new - [reported]
- UPoPS widescreen patcher for the Ubisoft Sands of Time (2016) - https://github.com/vhanla/UPoPS - checked 2026-11-21 - new - [reported]

## Searched, nothing found (2026-11-21)
VorpX profiles for any PoP game; Luke Ross; Flat2VR; UUVR or UnityVRMod tests on Lost Crown; Lost Crown mods on Nexus or GitHub; PoP in WidescreenFixesPack; a FOV or free-camera tool for Forgotten Sands.

## Best first step [hypothesis]
Sands of Time (GOG or Ubisoft): a stereo-correct shader fix, FOV and widescreen tools, and a known 60 FPS physics limit already exist. Two Thrones second. Check the Steam build against GOG, because the Helix fixes were tested on GOG.

## Check-in 2026-11-29
- PCGamingWiki, Prince of Persia (2008), two edits on 2026-11-21 (09:04 and 12:35 UTC, possibly after the first pass): the Widescreen resolution section now offers a binary-modified copy of the launcher that removes the maximum resolution cap; the other edit touches audio (OpenAL Soft) and the folder notes - https://www.pcgamingwiki.com/wiki/Prince_of_Persia_(2008) - checked 2026-11-29 - new - [reported]
- That launcher is a changed copy of the publisher's binary, so it is not linked or used here; the registry resolution setting is the clean route for a headset-sized render - [hypothesis]
- Not cited: an Android port of the Xbox 360 PoP 2008 built on the ReXGlue static recompiler (repo created 2026-11-24); its release APK would carry recompiled game code, and it is the Xbox 360 build - checked 2026-11-29 - not for us - [reported]
- Still no PoP game on the VorpX supported-games list - https://www.vorpx.com/supported-games/ - checked 2026-11-29 - [reported]
- Searched again, nothing found: a PoP 2008 VR mod, Luke Ross, Flat2VR, a 3Dmigoto or VorpX profile (web search and GitHub search) - checked 2026-11-29 - [reported]
- A third-party VR mod for another 32-bit D3D9 game (Psychonauts, 2005) uses a d3d9 proxy into a DXVK fork with an OpenXR session; see the library inbox drop `2026-11-29-gr-dxvk-openxr-d3d9-vr-pattern.md` - checked 2026-11-29 - new - [reported]; the same route could fit the Scimitar and Jade titles - [hypothesis]
