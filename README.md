# DMC5DLSS 2.0.4

REFramework plugin for **Devil May Cry 5** (DirectX 12) that replaces the game's TAA with
**NVIDIA DLSS** or **AMD FSR 3.1 / FSR 4**, and adds **DLSS frame generation**. The game has no
upscaler of its own; this gives it native anti-aliasing (DLAA) and upscaling from Quality to
Performance, with the game's bloom, depth of field, tonemapping (and RenoDX HDR) on top of the
upscaled image.

DLSS: NVIDIA RTX graphics card (frame generation: RTX 40/50). FSR 3.1: any DirectX 12 graphics
card; FSR 4: Radeon cards that support it (AMD's runtime picks). Needs **REFramework**, which comes with it (a nightly build: the stable
release v1.5.9.1 crashes with frame generation). **ReShade isn't needed any more** (2.0): DMC5DLSS hooks the game's DirectX 12
calls itself. ReShade can stay installed for other add-ons such as RenoDX HDR, which still work
with it.

## What's new in 2.0.4

- **2.0.4**: the render resolution no longer flips back and forth when something else changes the
  game's render scale: the script holds it every frame, just before the game renders (thanks
  colardocookie, RE2DLSS #7). Also a fix for ReShade with newer DirectX 12 runtimes.

## What's new in 2.0.3

- **2.0.3**: works with REFramework's stable release v1.5.9.1 too, and REFramework now comes
  with DMC5DLSS.
  - **REFramework included** (nightly build 01467, `dinput8.dll`): the stable release v1.5.9.1
    crashes the game as soon as frame generation starts (its own overlay keeps room for only
    three back buffers, frame generation's swapchain has six; fixed in REFramework's nightly
    builds). If an older REFramework is installed later, DMC5DLSS keeps frame generation off and
    says why in its menu instead of crashing.
  - **DMC5DLSS's settings show in REFramework's menu with the stable release**: they were only shown
    with REFramework's newer plugin API, though v1.5.9.1 has everything they need.
  - **Stuck on "waiting for TAA" with ReShade installed**: when REFramework loaded DMC5DLSS at the
    same moment ReShade hooked DirectX 12, ReShade could overwrite DMC5DLSS's hook and the game's
    graphics device went unseen. DMC5DLSS now checks its hook before the game creates the device
    and hooks again on top of ReShade's.

## What's new in 2.0.2

DMC5DLSS goes from 1.1.0 straight to 2.0.2, the version of the Resident Evil mods it shares its
code with.

- **No ReShade needed.** DMC5DLSS is now one REFramework plugin (`reframework\plugins\DMC5DLSS.dll`)
  with its own DirectX 12 hooks; what it does to the picture is unchanged. With ReShade installed
  (for RenoDX HDR, for example), the two work together.
- **Settings in REFramework's menu** (Insert), saved in `DMC5DLSS.ini`; 1.x's settings come over.
- **Lower latency with DLSS frame generation**: Reflex's wait happens right before the game reads
  input (keyboard and mouse, controllers), through REFramework, instead of after the game has
  already read the frame's input. **NVIDIA Reflex**: On, or On + Boost (keeps the GPU's clocks up).
- **The Resident Evil mods' 2.0.1 and 2.0.2 fixes**: steadier with swapchain resizes (exclusive
  full screen, resolution changes); no crash at startup without ReShade; DLSS gets the same kind of
  DirectX 12 objects as frame generation; buffers created by other code (such as a driver
  library) are found.
- **Crash logging**: crashes are logged in `DMC5DLSS.log` with where they happened, also outside
  DMC5DLSS, and `DMC5DLSS-crash.dmp` is written next to the game.

## What it does

- **DLSS or FSR 3/4 in place of TAA** (F9 to switch on and off): DLSS Super Resolution 310.9.16,
  or AMD FSR (SDK 2.4.0: FSR 4 where the GPU supports it, FSR 3.1 elsewhere), takes the game's own
  colour, depth, motion vectors and camera jitter.
- **Correct motion vectors** (1.1.0): Devil May Cry 5 keeps its motion vectors in different channels
  from the Resident Evil games; 1.0.0 handed them to DLSS, FSR and frame generation as they were,
  so the motion they got was wrong (DLSS found almost no usable history). They're now converted,
  and the camera jitter the game leaves in them is taken out, as DLSS and FSR expect (Advanced tab,
  "Motion vectors without the camera jitter", on).
- **DLSS mode matches the render resolution** (1.1.0): DLSS was created in Quality mode at every
  render resolution; Balanced and Performance now run as Balanced and Performance.
- **Upscaler**: Auto (default: DLSS on RTX cards, FSR otherwise), DLSS, or FSR 3.1 / FSR 4.
- **Render resolution**: Native (100%: DLAA, or FSR's native anti-aliasing), Quality (67%),
  Balanced (58%) or Performance (50%) set the game's render scale (its Image Quality setting) while
  upscaling is on, and keep it there if the in-game slider moves. "Game's Image Quality slider"
  leaves it to the menu. This needs REFramework: the bundled script
  `reframework\autorun\DMC5DLSS.lua` sets the render scale.
- **Upscaling**: below 100%, DLSS/FSR render the full output resolution, and the game's bloom,
  glare, cutscene depth of field and tonemapping (and RenoDX's HDR, if installed) run on it at full
  resolution. The HUD and the game's own sharpening are drawn at full resolution as usual.
- **Frame generation**: Off (default) or DLSS 2x / 3x / 4x / Dynamic (NVIDIA Streamline 2.14.16,
  RTX 40/50; 3x and 4x need an RTX 50; with NVIDIA Reflex). It uses the game's depth, motion
  vectors and camera, works with either upscaler, and gets the picture without the HUD so the HUD
  doesn't warp. Exclusive full screen (and HDR) works. Switching it on takes a game restart. (FSR
  frame generation isn't offered in this game yet: its picture came out wrong.)
- **Sharper textures at lower render sizes** (on by default): a mip bias of log2(render scale) on
  the game's material textures, as NVIDIA recommends. It follows the render resolution as it
  changes, without a restart.
- **DLSS model**: Automatic (default: K, M at Performance, as NVIDIA recommends), or K, J, L or M
  (DLSS 4.5) at every resolution, or NVIDIA's default.
- **Sharpening** (Settings tab, off by default): extra contrast-adaptive sharpening of the upscaled
  image (AMD's RCAS): after DLSS, or FSR's own for FSR.
- **Game exposure** (off by default, Advanced tab): gives DLSS and FSR 3.1 the picture's real
  exposure instead of letting them estimate it.
- **Effect mask** (experimental, off by default, Advanced tab; 1.1.0): the game's anti-aliasing has
  no mask for particles and effects, so the add-on can make one from the picture before and after
  the game draws its effects, for DLSS and FSR to trust the current frame more there. It's off
  because the game also draws ambient mist as particles, which the mask then covers too.

Settings are in REFramework's menu (Insert key) under **DMC5DLSS**: what's running at the top,
then Settings, Status and Advanced tabs. They're saved in `DMC5DLSS.ini` next to
`DevilMayCry5.exe` (2.0 copies 1.x's settings from `ReShade.ini`'s `[DMC5DLSS]` section the first
time).

## Install

**Updating from 1.x**: uninstall DMC5DLSS 1.x first (in Fluffy Mod Manager, or delete
`DMC5DLSS.addon64`). While `DMC5DLSS.addon64` is still there, 2.0 stays off and says so in its
menu section, so the two never run together.

**With Fluffy Mod Manager**: put `DMC5DLSS-2.0.4.zip` in Fluffy Mod Manager's Devil May Cry 5
`Mods` folder (or drag it onto the manager) and enable it. It installs into the game folder:

- `reframework\plugins\DMC5DLSS.dll` (the plugin: everything DMC5DLSS does, including Reflex's
  lower-latency timing)
- `dinput8.dll` (REFramework, nightly build 01467: see step 1 below)
- `nvngx_dlss.dll` (NVIDIA's DLSS runtime, 310.9.16)
- `streamline\` (NVIDIA's frame generation runtime, Streamline 2.14.16, with a copy of
  `nvngx_dlss.dll`)
- `amd_fidelityfx_loader_dx12.dll`, `amd_fidelityfx_upscaler_dx12.dll` and
  `amd_fidelityfx_framegeneration_dx12.dll` (AMD's FSR runtime, SDK 2.4.0)
- `reframework\autorun\DMC5DLSS.lua` (sets the render scale for the render resolution dropdown)
- `DMC5DLSS-README.md`, `DMC5DLSS-THIRD_PARTY_NOTICES.txt`, `DMC5DLSS-licenses\`

**By hand**: copy the contents of the zip's `DMC5DLSS` folder into the game folder (where
`DevilMayCry5.exe` is), leaving out `modinfo.ini`.

Then:

1. REFramework comes with DMC5DLSS (`dinput8.dll` next to `DevilMayCry5.exe`, nightly build 01467; it
   replaces a REFramework already installed there). DMC5DLSS loads as its plugin. Any REFramework with
   plugin API 1.10 or later runs DMC5DLSS, but frame generation needs one built on 2025-03-08 or
   later: the stable release v1.5.9.1 keeps room for only three back buffers while frame
   generation's swapchain has six, so its own overlay crashes the game ("Fatal D3D error (7)").
   With such a REFramework DMC5DLSS keeps frame generation off and says why in its menu.
2. In the game, keep the DirectX 12 renderer and Anti-Aliasing on TAA (DLSS/FSR replace that pass).
3. Open REFramework's menu (Insert), DMC5DLSS: upscaling is on by default (DLSS on RTX cards, FSR
   otherwise); pick a render resolution and, if you like, frame generation.

If the NVIDIA App has a DLSS model override for the game, it takes precedence over the model here.

## Notes

- 2.0.2 tested at 3840x2160 in exclusive full screen on an NVIDIA RTX card, both without ReShade
  and with ReShade + RenoDX HDR installed: DLSS and FSR 3.1 upscaling, each with DLSS frame
  generation 2x, Reflex at input, the settings in REFramework's menu, and resolution changes.
- 2.0 is new code under the hood (its own DirectX 12 hooks in place of ReShade's): if something
  that worked in 1.1.0 doesn't, `DMC5DLSS.log` next to `DevilMayCry5.exe` is the place to look,
  and 1.1.0 can still be installed instead.
- To cap the frame rate with DLSS frame generation, turn on V-Sync for the game in the NVIDIA app
  or Control Panel (and leave the game's own V-Sync off): with G-SYNC, Reflex then holds it just
  under the refresh rate.
- At 16:10 resolutions such as 2560x1600 the game draws into a 16:9 target, which the upscaled
  picture doesn't fit; the game's own upscaling is used there.
- If a Steam window has focus when the game starts, the game can wait in the background; click it
  or Alt+Tab to it.
- Earlier testing (1.x): at 3840x2160 with HDR (RenoDX) in exclusive full screen on an NVIDIA RTX card, with
  REFramework: DLAA and DLSS Quality / Balanced / Performance in gameplay, the title menu and
  cutscenes; FSR 3.1 upscaling at every render resolution; DLSS frame generation 2x. Also tested
  with RenoDX off.
- FSR 3.1/4 through this add-on is untested on Radeon cards so far.
- 1.1.0 was tested at 3840x2160 with DLSS at DLAA, Quality, Balanced and Performance and DLSS frame
  generation.
- Bloom looks a little stronger at low render resolutions; the game does the same with its own
  upscaling (F9 off), so that's expected.
- A few frames during loading may show the game's own upscaling; that's expected.
- The render scale the dropdown sets is the game's Image Quality setting, so the game saves it in
  `dmc5config.ini`. With upscaling off (F9) or the dropdown on "Game's Image Quality slider", the
  script puts the game's previous value back.
- `DMC5DLSS.log` next to `DevilMayCry5.exe` records what the add-on did and why it fell back, if
  it did; `streamline\sl.log` is NVIDIA's frame generation log.

## Building

`build.ps1` builds `bin\DMC5DLSS.dll` (the REFramework plugin) with Visual Studio 2022's C++ tools
(MSVC): `-Install` copies it, the NVIDIA and AMD runtimes and the REFramework script into the game
folder (switching off a 1.x install there);
`-Package` makes the Fluffy Mod Manager zip in `bin\release`. The runtimes aren't in the
repository: put NVIDIA's signed `nvngx_dlss.dll` 310.9.16 in `third_party\bin`, the Streamline
2.14.16 release's `bin\x64` in `third_party\streamline\bin\x64`, and AMD's signed FSR SDK 2.4.0 DLLs
(`Kits\FidelityFX\signedbin`) in `third_party\fidelityfx\bin`. `src\rdx` is the DirectX 12 hook
layer that serves ReShade's add-on API in place of ReShade. `docs\FINDINGS.md` describes how the
game renders and what the add-on changes (forked from RE2DLSS; its analysis is in
`docs\RE2-FINDINGS.md`); `docs\FRAMEGEN.md` covers FSR and frame generation.

## Licence

MIT (see `LICENSE`). Third-party code and NVIDIA's and AMD's runtimes: `THIRD_PARTY_NOTICES.txt`.
