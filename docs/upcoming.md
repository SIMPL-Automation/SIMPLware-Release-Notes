# Upcoming Release

There's a new release that will be ready soon! These release notes are **incomplete** and **subject to change**.

# v3.2.3 - No Ant left behind
<div class=h1Subtitle>
2026.12.11
</div>

## ✨ Shiny new stuff
Sorry, just the shiny old stuff for now 〰️

## ⏫ Level-ups
Steady as she goes 🚢

## 🪲 Bug fixes
- *(Tested)* Ants no longer fail tasks with `Failed to find transition position` errors when arriving at a workstation from storage [#9617] [#9685]
- *(Tested)* Ants no longer fail tasks with `Task create failure` errors when leaving a workstation due to their tote still showing as on its way there [#9459] [#9452]

## 💽 Firmware updates
No firmware updates required! ✅

## 🧪 Development improvements
Zippo 🔥

## 🚧 Known issues
- Mantises can occasionally deposit a tote onto the wrong P&D shelf [#9150]
- Manual Mantis extraction doesn't always prompt you to remove the tote that's blocking it [#9342]
- Storage Offset Collection can set the Z offset to 0 on shelf 1 [#9502]
- Robots with a 0% battery can't be initialized [#9143]
- Flo's Extract on the Robot Detail screen accepts a shelf location instead of a tote ID, and the robot then pulls out the shelf itself [#8866]
- Mantises sometimes stop behind each other during a fire alarm, and Flo then asks to re-initialize them and shows no fire alarm status [#9478] [#9480] [#9481]
- Some robots can reboot after a Wormhole crash [#9155] [#9349] [#9418]
- Robots can sometimes stay offline after a short 4G drop until they're power cycled [#8313] [#8199] [#8411]
- Robots can still lose their 4G connection now and then [#9259] [#9420]
- A Mantis can stall on a P&D pickup when no storage tunnels are available for it [#9565]
- Ants can sometimes form 4-way gridlocks [#8109]
- Totes can get stuck on P&Ds after a Mantis switches between the Tote Migration and Storage processes [#9644]
- Ants with totes can arrive at a full DPS and leave right away because empty Ants aren't brought to the station [#9375]
- After converting multi-compartment totes to 1-compartment, empty 1-compartment totes often aren't brought to decant workstations [#8667]
- After RVS starts, some Mantises can appear without bay assignments until statuses catch up [#8599]
- Some P&D levels and DPS shelves can't be enabled or disabled in Flo [#9508] [#9048]
- Flo can keep showing a tote as blocked after it has moved, and then won't let you extract it [#9665]
- On the Flo layout view, Mantis number badges can hide a robot's status color when zoomed out [#9483]
- Flo signs you out when your sign-in permission is removed or your PIN is reset [#9335] [#9336]
- Workstations sometimes show as Off on the Flo Workstation and Workstation Detail screens when Tote Induction is enabled [#7779]
- The on-screen keyboard cannot be used during Flo Tote Induction [#7907]
- Pressing Escape on the Flo Tote Induction screen does not return to the Workstation Detail screen when the tote label field has focus [#8342]
- On the Flo Containers screen, when lots of filters are selected, there is no room on smaller screens for the tote cards [#7851]
- The Flo Tote Detail screen doesn't show workstation tracking [#9484]
- CTS sometimes takes a long time to update container tags, so a Mantis can retry the same failed extract several times before the tote is marked inaccessible [#6576] [#9691]
- An Ant's battery level can jump up or down when it connects to or leaves a charger [#8383]
- Ants never show in "Moving" state [#7294]
- Old robot logs aren't always cleaned up, so a robot's SD card can fill and stop saving new logs [#8995] [#9712]

## 🚀 Deployment notes
- **New robot firmware?** NO
- **New Flo APK?** NO
- **New backend services:** NONE
- **Updated backend services:** GAS, MOM
- **Database migrations:** NONE
- **Helm configuration changes:** NONE
- **Downtime requirements:** Workstation safety zones must be locked for 15 minutes during deployment
