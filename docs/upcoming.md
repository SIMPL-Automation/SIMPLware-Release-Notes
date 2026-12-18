# Upcoming Release

There's a new release that will be ready soon! These release notes are **incomplete** and **subject to change**.

# v3.2.4 - Main Redis gets a break
<div class=h1Subtitle>
2026.12.18
</div>

## ✨ Shiny new stuff
Sorry, just the shiny old stuff for now 〰️

## ⏫ Level-ups
### *(Tested)* ⚡ Storage decisions get their own Redis [#9504]
Storage decisions now run on **their own Redis**, taking load off the **main Redis** so the **whole system** lags less! [#9850] [#9722] [#9723] [#9724] [#9725] [#9726] [#9817]

## 🪲 Bug fixes
Nothing to see here 🙈

## 💽 Firmware updates
No firmware updates required! ✅

## 🧪 Development improvements
- *(Tested)* The commissioning flush now clears Redis replicas too, so performance baseline reads no longer see leftover data [#9816]
- *(Tested)* RMS now has dedicated startup resources and a 15-minute startup window at Locust Grove so pods no longer crash-loop after node upgrades [#9821]

## 🚧 Known issues
- *(3.3.0)* *(Tested)* Ants with totes can arrive at a full DPS and leave right away because empty Ants aren't brought to the station [#9375]
- *(3.3.0)* *(Testing)* Flo's Extract on the Robot Detail screen accepts a shelf location instead of a tote ID, and the robot then pulls out the shelf itself [#8866]
- *(3.3.0)* *(Testing)* A Mantis can stall on a P&D pickup when no storage tunnels are available for it [#9565]
- *(3.3.0)* *(Testing)* After RVS starts, some Mantises can appear without bay assignments until statuses catch up [#8599]
- *(3.3.0)* *(Testing)* The on-screen keyboard cannot be used during Flo Tote Induction [#7907]
- *(3.3.0)* *(Testing)* Pressing Escape on the Flo Tote Induction screen does not return to the Workstation Detail screen when the tote label field has focus [#8342]
- *(3.3.0)* *(Testing)* On the Flo Containers screen, when lots of filters are selected, there is no room on smaller screens for the tote cards [#7851]
- *(3.3.0)* *(In Review)* The whole system can slow down for a moment when Mantis tasks start at large sites [#9801]
- *(3.3.0)* *(In Review)* Ants never show in "Moving" state [#7294]
- *(3.3.0)* *(In Dev)* An Ant leaving storage for a workstation can stop at the front of the workstation queue and never enter it until someone clears it manually [#9737]
- *(3.3.0)* *(In Dev)* Totes can get stuck on P&Ds after a Mantis switches between the Tote Migration and Storage processes [#9644]
- *(3.3.0)* *(In Dev)* On the Flo layout view, Mantis number badges can hide a robot's status color when zoomed out [#9483]
- *(3.3.0)* *(In Dev)* Flo signs you out when your sign-in permission is removed or your PIN is reset [#9335] [#9336]
- *(3.3.0)* *(To Do)* Mantises sometimes stop behind each other during a fire alarm, and Flo then asks to re-initialize them and shows no fire alarm status [#9478] [#9480] [#9481]
- *(3.3.0)* *(To Do)* Mantises that can't use any of their P&Ds sit in Rest, and Flo gives no warning or reason [#9200]
- *(3.3.0)* *(To Do)* Totes tagged to be excluded, such as with a quarantine tag, can still be chosen for product pack and container demands when they were tagged after ranking [#9076]
- *(3.3.0)* *(To Do)* Some P&D levels and DPS shelves can't be enabled or disabled in Flo [#9508] [#9048]
- *(3.3.0)* *(To Do)* Flo can keep showing a tote as blocked after it has moved, and then won't let you extract it [#9665]
- *(3.3.0)* *(To Do)* Workstations sometimes show as Off on the Flo Workstation and Workstation Detail screens when Tote Induction is enabled [#7779]
- *(3.3.0)* *(To Do)* The Flo Tote Detail screen doesn't show workstation tracking [#9484]
- *(3.3.0)* *(To Do)* Ants can keep delivering totes to a workstation after it has been turned off [#9836]
- *(3.3.0)* *(To Do)* A Mantis can show as moving on a manual move from Flo to some DM codes without actually moving [#9840]
- *(3.3.0)* *(To Do)* In Flo container search, narrowing a prefix that just listed containers can return no matches [#9846]
- Mantises can occasionally deposit a tote onto the wrong P&D shelf [#9150]
- Manual Mantis extraction doesn't always prompt you to remove the tote that's blocking it [#9342]
- After converting multi-compartment totes to 1-compartment, empty 1-compartment totes often aren't brought to decant workstations [#8667]
- Storage Offset Collection can set the Z offset to 0 on shelf 1 [#9502]
- Robots with a 0% battery can't be initialized [#9143]
- Some robots can reboot after a Wormhole crash [#9155] [#9349] [#9418]
- Robots can sometimes stay offline after a short 4G drop until they're power cycled [#8313] [#8199] [#8411]
- Robots can still lose their 4G connection now and then [#9259] [#9420]
- Ants can sometimes form 4-way gridlocks [#8109]
- CTS sometimes takes a long time to update container tags, so a Mantis can retry the same failed extract several times before the tote is marked inaccessible [#9691]
- An Ant's battery level can jump up or down when it connects to or leaves a charger [#8383]
- Old robot logs aren't always cleaned up, so a robot's SD card can fill and stop saving new logs [#8995] [#9712]

## 🚀 Deployment notes
- **New robot firmware?** NO
- **New Flo APK?** NO
- **New backend services:** NONE
- **Updated backend services:** MOM, SVS, TOM
- **Database migrations:** NONE
- **Helm configuration changes:**
  - *(Tested)* Deploy the new redis-storage-orchestration chart first, then roll TOM, MOM and SVS with the storage orchestration Redis settings, following the 3.2.3 to 3.2.4 cutover runbook [#9723] [#9725] [#9726]
- **Downtime requirements:** 30 minutes full system downtime due to RMS base chart changes for 3.3.0
