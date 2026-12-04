# Upcoming Release

There's a new release that will be ready soon! These release notes are **incomplete** and **subject to change**.

# v3.2.2 - Through the Wormhole
<div class=h1Subtitle>
2026.12.07
</div>

## ✨ Shiny new stuff
### *(Testing)* 🛠️ Wormhole Ops (by HC Robotics) [#8618] [#8945]
Run **batch robot firmware upgrades** from this new convenient robot commissioning UI!

![Device Overview](_media/screenshots/3.2.2/WormholeOpsDeviceOverview.png)

- From **Device Overview**, commissioners can update firmware, reboot, change network settings or download logs for **many robots at once**

![Batch actions on Device Overview](_media/screenshots/3.2.2/WormholeOpsBatchActions.png)

- The **Upgrade Tasks** page shows the progress of every batch firmware update, reboot or config change, with a **pass or fail for each robot** and its logs for troubleshooting
- **Firmware Management** keeps a site **firmware library**, filled by upload or imported from cloud storage

![Firmware Management](_media/screenshots/3.2.2/WormholeOpsFirmwareManagement.png)

- **Search Devices** finds every **robot and Wormhole** on the site network and lists each one's serial number, IP, firmware versions and battery

## ⏫ Level-ups
### *(Testing)* 📊 Task failures at a glance [#8829]
The **Robot Tasks dashboard** now breaks down **Ant and Mantis task failures**!

![Robot Tasks task-failure tables](_media/screenshots/3.2.2/RobotTasksFailureTables.png)

- Ants and Mantises now each have their own **task-failure table** on the Robot Tasks dashboard in Superset.
- All 11 **Prod Superset dashboards** are now version-controlled and deploy **per site** from code.

## 🪲 Bug fixes
- *(Testing)* Totes no longer stall in P&Ds due to a P&D reservation that wasn't released when an Ant's next pickup was canceled [#9487] [#9488]
- *(Tested)* During Tote Migration, two robots no longer try to drop totes into the same P&D [#9454] [#9507]
- *(Tested)* Mantises in some aisles no longer fail tasks with `anti-pinch sensor` errors due to a 1 mm position miscalculation that made their arms extend to the wrong distance during a rib grab [#9544]

## 💽 Firmware updates
No firmware updates required! ✅

## 🧪 Development improvements
- *(Testing)* Robot CAN and NXP logs now reach Puls for robots whose serial ends in MT or AN [#9338]
- *(Testing)* RAP can now pull bot logs from 42 more Locust Grove Ants (A-172 to A-213) [#9585]
- *(Tested)* Loki MinIO pods no longer set off false memory alerts from cached memory [#9462]
- *(Tested)* Microsoft-managed AKS Arc pods no longer page the team when they run out of memory [#9505]

## 🚧 Known issues
- Mantises can occasionally deposit a tote onto the wrong P&D shelf [#9150]
- Manual Mantis extraction doesn't always prompt you to remove the tote that's blocking it [#9342]
- Storage Offset Collection can set the Z offset to 0 on shelf 1 [#9502]
- Robots with a 0% battery can't be initialized [#9143]
- Flo Verify can show tote information that's out of sync [#9296]
- Flo's Extract on the Robot Detail screen accepts a shelf location instead of a tote ID, and the robot then pulls out the shelf itself [#8866]
- Mantises sometimes stop behind each other during a fire alarm, and Flo then asks to re-initialize them and shows no fire alarm status [#9478] [#9480] [#9481]
- Some robots can reboot after a Wormhole crash [#9155] [#9349] [#9418]
- Robots can sometimes stay offline after a short 4G drop until they're power cycled [#8313] [#8199] [#8411]
- Robots can still lose their 4G connection now and then [#9259] [#9420]
- A Mantis can stall on a P&D pickup when no storage tunnels are available for it [#9565]
- Ants can sometimes form 4-way gridlocks [#8109]
- Ants with totes can arrive at a full DPS and leave right away because empty Ants aren't brought to the station [#9375]
- After converting multi-compartment totes to 1-compartment, empty 1-compartment totes often aren't brought to decant workstations [#8667]
- After RVS starts, some Mantises can appear without bay assignments until statuses catch up [#8599]
- Some P&D levels and DPS shelves can't be enabled or disabled in Flo [#9508] [#9048]
- On the Flo layout view, Mantis number badges can hide a robot's status color when zoomed out [#9483]
- Flo signs you out when your sign-in permission is removed or your PIN is reset [#9335] [#9336]
- Workstations sometimes show as Off on the Flo Workstation and Workstation Detail screens when Tote Induction is enabled [#7779]
- The on-screen keyboard cannot be used during Flo Tote Induction [#7907]
- Pressing Escape on the Flo Tote Induction screen does not return to the Workstation Detail screen when the tote label field has focus [#8342]
- On the Flo Containers screen, when lots of filters are selected, there is no room on smaller screens for the tote cards [#7851]
- The Flo Tote Detail screen doesn't show workstation tracking [#9484]
- CTS sometimes takes a long time to update container tags [#6576]
- An Ant's battery level can jump up or down when it connects to or leaves a charger [#8383]
- Ants never show in "Moving" state [#7294]
- Old robot logs aren't always cleaned up, so a robot's SD card can fill and stop saving new logs [#8995]

## 🚀 Deployment notes
- **New robot firmware?** NO
- **New Flo APK?** NO
- **New backend services:** NONE
- **Updated backend services:** CRS, CTB, MOM, POP, PUT, RAP, RCS
- **Database migrations:** NONE
- **Helm configuration changes:**
  - *(Testing)* Run `hdeploy wormhole-ops` to install the Wormhole Device Ops Console, and set `backendPublicHost` if it's reached through a port-forward so robots get a reachable firmware download link [#8792]
  - *(Tested)* Run `hdeploy grafana` for the updated K8s memory dashboards, then plan and apply `simpl/prod/monitor` in Terraform to update the memory alert rules (dev is already applied) [#9462] [#9505]
- **Downtime requirements:** 30 minutes full system downtime
