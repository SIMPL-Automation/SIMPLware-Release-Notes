# Upcoming Release

There's a new release that will be ready soon! These release notes are **incomplete** and **subject to change**.

# v3.3.0 - The big lift
<div class=h1Subtitle>
2027.01.11
</div>

## ✨ Shiny new stuff
### *(Tested)* 🏋️ GTP pre-lift [#9182]
Ants now **raise their next tote while waiting on deck**, cutting wait time between picks at GTP workstations!

- *(Tested)* GAS now manages the GTP workstation queue and runs the **on-deck pre-lift sequence** at a configurable lift height, retiring the legacy RQS service and queue mode [#9608] [#9609] [#9610] [#9612] [#9613] [#9838]

### *(Tested)* 🚧 Smarter Safety Zone routing [#8873] [#8681]
Ants planning new routes now **favor paths that avoid locked Safety Zones**, so fewer get stuck waiting on one!

<!-- ![Ant detouring around a locked Safety Zone](_media/screenshots/3.3.0/AntSafetyZoneDetour.png) -->

### *(In Review)* 🎫 Support tickets in Flo [#9010]
Flo now has a built-in **Support tickets** workflow that captures screens, attaches diagnostics, and syncs directly with SIMPL's support desks!

- *(In Review)* Open **Support tickets** in Flo and start a new ticket to pick what it is about, see existing open tickets for those objects, and dock the form as a **strip** while you capture or record other Flo screens, attach photos or recordings, and include device logs [#10140] [#10143]
<!-- ![New support ticket form docked as a strip in Flo](_media/screenshots/3.3.0/SupportTicketFormStrip.png) -->
- *(In Review)* Search across the site for support tickets, **follow tickets**, open attachments, and see whether each support desk (**Zendesk**, **Azure DevOps**, or **IBM Maximo**) received your ticket and any updates made there [#9380] [#10141] [#10142] [#10144] [#10145] [#10146]
<!-- ![Support ticket detail with attachments and desk status in Flo](_media/screenshots/3.3.0/SupportTicketDetail.png) -->

### *(Testing)* ⏱️ Auto-dismiss in Flo [#7565]
Flo has a new **Auto-dismiss** card that sends Ants on from a GTP workstation on their own, so the queue keeps moving!

- On a GTP workstation's **Workstation Detail screen**, find the new **Auto-dismiss card** under Tote Induction and press **Start** to turn it on
<!-- ![Auto-dismiss card on the Workstation Detail screen](_media/screenshots/3.3.0/AutoDismissCard.png) -->
- Set **Min dwell** and **Max dwell** on the card to choose how long each Ant waits before it's dismissed; new Ants wait a random time in that range
<!-- ![Auto-dismiss dwell range picker](_media/screenshots/3.3.0/AutoDismissDwellRange.png) -->
- While it's on, a yellow **Auto-dismissing** label shows on the workstation, and the card shows the waiting Ant with a **countdown** to its dismiss
<!-- ![Auto-dismissing label and waiting Ant countdown](_media/screenshots/3.3.0/AutoDismissingCountdown.png) -->

### *(To Do)* 📋 About robot in Flo [#7631]
Flo has a new **About robot** screen that shows each robot's configuration, hardware and firmware at a glance!

- *(To Do)* Open a robot's detail in Flo and go to **About** to see its **configuration**, **factsheet** (hardware and firmware) and **log streaming status**, all read-only [#7426] [#8346] [#9832] [#9833] [#9997]
<!-- ![About robot screen](_media/screenshots/3.3.0/AboutRobot.png) -->
- Filter the **robot list** by **firmware version** to find every robot running a given version
<!-- ![Robot list filtered by firmware version](_media/screenshots/3.3.0/RobotFirmwareVersionFilter.png) -->

### *(Testing)* 🧭 Jump to node in Flo [#9583]
Type a node label, **scan a DM code**, or enter coordinates in Flo, and the layout jumps to and centers that spot!

<!-- ![Jump to node search on the Flo layout](_media/screenshots/3.3.0/JumpToNode.png) -->
- *(In Dev)* On the **Flo layout**, tap the **Jump to coordinate** button and enter an **X and Y coordinate** to center the layout on that location [#7910]
<!-- ![Jump to coordinate dialog on the Flo layout](_media/screenshots/3.3.0/JumpToCoordinate.png) -->

## ⏫ Level-ups

### *(In Dev)* 🧹 Safer robot clears [#9255]
Clearing or taking a robot out of commission is now **coordinated end-to-end**, preventing half-cleared tasks and phantom faults!

- *(In Dev)* Robot clears now **coordinate across planning, storage, and workstation services** with a clear `CLEARING` status and explicit rejection feedback in Flo when a robot cannot safely be cleared or taken out of commission [#10408] [#9279] [#9280] [#9282] [#9284] [#9285] [#9286] [#9287] [#9445] [#9512] [#9543] [#9558] [#9559] [#9563] [#9586] [#9587] [#9667] [#9668] [#9669] [#9702] [#9703] [#9705] [#9706] [#9707] [#9739] [#9774] [#9775] [#9776]

### *(Testing)* 📦 Aisle 8 enabled at Locust Grove [#9594]
Robots at Locust Grove can now **store and retrieve totes in aisle 8**!

### *(In Dev)* 🔄 Rotate totes in Flo [#9334]
Flo now lets you **rotate a tote where it is**, without going through teleport!

- Open the tote's **Tote Detail screen** in Flo, press **Rotate**, and choose the new orientation; Rotate is available for totes on a shelf, a robot, a P&D, or a DPS workstation
<!-- ![Rotate button on the Tote Detail screen](_media/screenshots/3.3.0/RotateTotes.png) -->

### *(Testing)* 🔐 Manual task permission in Flo [#9802]
Admins can now **limit who can run manual robot tasks** in Flo with a dedicated permission!

- Without the new permission, **Move**, **Extract** and **Deposit** on the robot detail screens, and **Move Ant** on the node detail screen, show **disabled**, and tapping one explains why

### *(To Do)* 👤 Puls user management [#9569]
Users, roles and permissions are now **managed once in Puls** for every site, so user changes and access fixes reach sites faster and **end users get faster response times**!

- *(To Do)* Puls syncs **users, roles, and permissions** down to each site so operators sign in locally with one account and PIN, and administrators can **manage those users, roles, and permissions in Puls** [#9790] [#9791] [#9792] [#9794] [#9795] [#9796] [#9798] [#9888]
- *(In Review)* Flo now signs operators in over the site's **dedicated authentication connection** with TLS encryption [#9793] [#9797] [#9902]
- *(Testing)* A confirmation from one site no longer stops a **user change meant for another site**, such as removing a user, from being delivered [#10122]

### *(In Dev)* 🗺️ Clearer reasons when path planning fails [#9519] [#9373]
Path planning failures now **report the specific reason**, so site teams can diagnose blocked routes without digging through logs!

### *(In Dev)* *(Might be pushed)* 📡 Reliable Puls telemetry [#8633] [#9857]
Site telemetry to Puls now **buffers safely until confirmed** and tracks whether each receiver is connected!

- *(In Dev)* Sending services keep **unconfirmed messages in their own area Redis** (`redis-analytics`) until Puls acknowledges durable delivery, track live receiver connection status so analytics data isn't silently dropped during brief disconnects, and drop the unused worker-task update flow [#8626] [#8627] [#8628] [#8957] [#9566] [#9686] [#9687] [#9727]
- *(Testing)* When an administrator removes a site, that site **no longer stays listed as down**, and a site that comes back is **tracked again** once it answers [#9906] [#10105]
- *(In Dev)* Puls now records **tote moves**, including each tote's location, orientation and timing, along with **Mantis status and configuration updates** [#8301]

### *(In Dev)* 📊 Faster Puls workstation analytics [#8789] [#8786]
Puls now captures **workstation queue capacity, ideal and current WIP, and faster demand-event history** for SLA reporting!

- *(In Dev)* Puls records **queue capacity** and **ideal vs. current WIP** per workstation [#9390] [#9391] [#9413]
- *(Tested)* Workstation demand events now write to a **dedicated derived table**, speeding up multi-day SLA queries [#9298]

### *(In Review)* 📈 Secure Puls dashboards [#9653]
Puls Superset dashboards are now **reachable over HTTPS with Azure AD sign-in** and tagged by tenant and site!

- *(In Review)* Superset is now served over **HTTPS** at `superset.simplautomation.com` (and dev) with Azure AD sign-in, and dashboards deploy cleanly with **tenant and site tags** instead of name prefixes [#9615] [#9654] [#9718] [#9719] [#9787] [#9807] [#9823]
- *(In Review)* New sites now get the **current Safety Zone dashboard** in Puls, including rebuilt charts for resolving locks and a new **Reasons** tab, so site teams can see why Safety Zones were locked [#9735]

## 🪲 Bug fixes
- *(Testing)* Ants no longer keep delivering totes to a workstation after it has been turned off [#9760] [#9459] [#9836]
- *(Testing)* Robots already inside a gridlock area when a gridlock reservation is created are now included in the reservation so gridlocks are avoided properly [#9851] [#9503] [#9509]
- *(In Review)* Mantises on the same aisle no longer oscillate endlessly near the aisle end when displacing each other [#10108] [#10408] [#10109]
- *(In Review)* Ants no longer get stuck at a workstation when their exit is refused due to an existing area transfer [#10408] [#10433]
- *(In Review)* Clearing an empty Ant no longer leaves its old area transfer open and disrupting subsequent robot work [#10408] [#10434]
- *(In Review)* Ants are no longer sent to pick up totes from P&D drop shelves they cannot leave [#10331] [#10332]
- *(In Dev)* Mantises no longer stall when picking up from a P&D because no storage tunnels are returned [#10085] [#9565]
- *(In Dev)* Ants leaving storage for a workstation no longer stop at the front of the workstation queue without entering it [#9617] [#9463] [#9737]
- *(Testing)* Totes no longer get stuck on P&Ds when a Mantis switches between the Tote Migration and Storage processes [#9641] [#9651] [#9644]
- *(Tested)* Mantis storage planning no longer stalls for 20+ seconds when choosing totes to extract or open shelves, improving Mantis throughput [#10106] [#9571]
- *(Tested)* Storage planning work is now distributed evenly across MOM pods instead of overloading a single pod [#10106] [#9088]
- *(Tested)* Mantises can now pick up totes from any valid transfer location during area transfers instead of skipping non-shelf locations [#10106] [#9352]
- *(To Do)* A Mantis no longer stays stuck on its task after an auto-clear, so it can take new tasks without a manual clear and the robots behind it are no longer held up [#10408] [#10410]
- *(Tested)* Mantises now auto-clear after a failed extract or deposit when the failure matches a general Mantis auto-clear setting, instead of staying faulted until someone clears them [#9893] [#9901]
- *(Testing)* Storage Offset Collection no longer resets the shelf 1 X and Y offsets on an empty tunnel, so offsets set beforehand are kept [#9502] [#9883]
- *(Tested)* Locking a safety zone while its gate is open now puts the zone into Occupied state instead of Safe [#9635]
- *(To Do)* *(Might be pushed)* The Safety Zone Locks dashboard now shows fixes for containers and Mantises in renamed Safety Zones and the reasons containers were inaccessible, instead of leaving fixes out or showing "No reason recorded" [#9734]
- *(Testing)* Flo's Extract action on the Robot Detail screen no longer accepts a shelf location instead of a tote ID, preventing robots from trying to pull out a shelf [#8866]
- *(In Review)* Services no longer crash when they encounter an unrecognized enum value from a newer model release, logging it instead [#9023]
- *(Testing)* SRS no longer deadlocks when locking multiple subgrids at once under heavy site load [#9835]
- *(In Review)* Ants no longer stall at workstation entrances after a burst of workstation shutdowns [#9896]
- *(In Review)* Ants no longer get stuck at a DPS when another Ant wins the shelf reservation race [#10387]
- *(Tested)* Empty Ants are now brought to a full DPS when all totes on its shelves are dismissed, so loaded Ants no longer arrive and leave right away [#9375]
- *(Tested)* Mantis tasks no longer complete prematurely when robot command updates arrive out of order [#9417]
- *(Tested)* MOM no longer starts a new planning cycle for a robot before its previous task reservation has been cleared [#9366]
- *(Tested)* Mantises now use their configured coordinate tolerance when checking position before an extract or deposit, avoiding unnecessary repositioning moves [#9453]
- *(Tested)* Removed obsolete workstation bias logic from MOM storage planning [#8121]
- *(Testing)* Flo now signs you out immediately when your sign-in permission is removed or your PIN is reset [#9335] [#9336]
- *(Testing)* Flo no longer keeps losing its sign-in connection on a slow device, so operators can still sign in [#10366]
- *(In Review)* Ants now show their Moving state properly in Flo instead of staying Idle while moving [#7294]
- *(Testing)* Mantises no longer appear without bay assignments in Flo after RVS starts [#8599]
- *(Testing)* The on-screen keyboard now works on the Flo Tote Induction screen [#7907]
- *(Testing)* Pressing Escape on the Flo Tote Induction screen now returns to the Workstation Detail screen even when the tote label field has focus [#8342]
- *(Testing)* On the Flo Containers screen, selecting many filters no longer crowds out tote cards on smaller screens [#7851]
- *(Testing)* On the Flo layout view, Mantis number badges no longer hide a robot's status color when zoomed out [#9483]
- *(Testing)* When multiple sensors fail during a Mantis check, all failing sensors (up to 10) are now reported instead of only the last one [#9151]
- *(Testing)* Robot log-stream status no longer drops its last known CAN filter and enabled state when a robot goes offline [#8950]

## 💽 Firmware updates
### All robots
- Wormhole: `TBD`

### Mantis 2.5
- NXP: `TBD`

### Mantis 2.6
- NXP: `TBD`

### Ant 3.0
- NXP: `TBD`

### Ant 3.1
- NXP: `TBD`

## 🧪 Development improvements
- *(To Do)* Removed unnecessary public IPs from Azure VMs now that Bastion is in place [#801]
- *(To Do)* Moved QA1–4, Puls Dev, and Puls Prod AKS cluster control planes to private access over the SIMPL VPN [#10368] [#10369] [#10370] [#10371]
- *(To Do)* *(Might be pushed)* Added Wiz security scanning for Kubernetes clusters and Azure DevOps pipelines [#8499] [#8631]
- *(Tested)* RAP now supports Kafka commands to pause or resume bot log pulls per robot and manage its robot map without a redeploy [#9752]
- *(Testing)* `hdeploy simplware` now supports `--only` to deploy selected services while preserving all other running subcharts [#9029]
- *(In Dev)* Added an interactive Helm script to update fleet-wide Ant settings such as battery parameters [#8124]
- *(In Dev)* *(Might be pushed)* Puls dashboard data views are now created and updated during Helm deployment instead of when PUT starts, so view errors show up during deployment and views stay aligned with the dashboards [#9469]
- *(To Do)* Added log alerts and service heartbeats for the new support ticket services (POFS, SSS, and gateways) across Puls and site environments [#10429]
- *(Testing)* Commissioning jobs now clean up finished pods automatically and fail cleanly when stuck instead of lingering for 24 hours [#9312]
- *(Testing)* Cleaned up old commissioning bundles and container records [#8506]
- *(In Review)* Created the QA5 greenfield environment in Terraform [#8540]
- *(In Review)* Granted Key Vault Contributor access to Azure environment CEGs in Terraform [#10163]
- *(Tested)* Made the Grafana Alloy LoadBalancer service internal on QA1–4 and Puls production [#9681]
- *(Tested)* Fixed `simpl-rbac` so `PlsSplDCldReg` members can port-forward in Puls Dev and removed deprecated `efk` RBAC bindings [#9055]
- *(Testing)* POP MQTT client IDs now include tenant and site codes so brokers can tell sites apart [#7655]
- *(Testing)* Added DNS names to public IPs in Terraform across environments [#7166]
- *(In Dev)* Updated IMS to use the shared SDK container template expansion and tag policy [#8889]
- *(In Dev)* Updated RSS to read rest positions from robot info and run cleanly in the Site Performance Baseline QA environment [#9738]
- *(In Dev)* Added task type and robot mode to AMS task creation logs for Site Performance Baseline analysis [#9837]
- *(Testing)* Added a reusable Flo permission component to standardize enabling/disabling widgets and permission tooltips [#9542]
- *(Testing)* Added CI pipeline parallelism and shared build caching across Kotlin/Gradle pipelines [#7693]
- *(Testing)* Sped up `simpl-spring-kafka`, `simpl-spring-redis`, and `simpl-spring-mqtt` CI pipelines with single-compile builds and Gradle caching [#8831]
- *(Testing)* Optimized Flo's unit test suite to run faster [#8828]
- *(Testing)* USA, USAM, and the MQTT delivery sweep now share one lock and work queue, so a stuck delivery sweep can no longer run twice at once [#9907]
- *(Tested)* Staff can reach the Azure Key Vaults while connected to the Azure VPN [#9873]
- *(Tested)* Teams notifications for Kubernetes alerts now look clearly different when an alert fires and when it resolves [#9891]
- *(In Dev)* *(Might be pushed)* Services now create fewer stale references when records are saved and deleted at the same time, reducing repeated data inconsistency errors across the system [#9855]
- *(In Dev)* *(Might be pushed)* Added an Azure DevOps pipeline for SRS [#8847]
- *(To Do)* Locust Grove now has more free storage space for recovering from a drive failure, reducing the risk of a site-wide outage, and still keeps 14 days of logs [#10449]

## 🚧 Known issues
- *(3.3.1)* *(To Do)* A Mantis can stay stuck in Processing on a command that never finishes until someone manually clears and re-initializes it [#9757] [#10408] [#10430]
- *(3.3.1)* *(To Do)* Ants that briefly go offline when dismissed from a workstation can stay stranded there and stall the workstation queue until an operator manually clears them [#9922] [#9925]
- *(3.3.1)* *(To Do)* Clearing a Mantis while an RMS retry is running can leave its old task active so it refuses new tasks until cleared again [#10408] [#10431]
- *(3.3.1)* *(To Do)* Mantises that can't use any of their P&Ds sit in Rest, and Flo gives no warning or reason [#9200]
- *(3.3.1)* *(To Do)* Flo can keep showing a tote as blocked after it has moved, and then won't let you extract it [#9665]
- *(3.3.1)* *(To Do)* A Mantis can show as moving on a manual move from Flo to some DM codes without actually moving [#9840]
- *(3.3.1)* *(To Do)* Some P&D levels and DPS shelves can't be enabled or disabled in Flo [#9508] [#9048]
- *(3.3.1)* *(To Do)* Totes tagged to be excluded, such as with a quarantine tag, can still be chosen for product pack and container demands when they were tagged after ranking [#9076]
- *(3.3.1)* *(To Do)* In Flo container search, narrowing a prefix that just listed containers can return no matches [#9846]
- *(3.4.0)* *(To Do)* Mantises sometimes stop behind each other during a fire alarm, and Flo then asks to re-initialize them and shows no fire alarm status [#9478] [#9480] [#9481]
- *(3.4.0)* *(To Do)* After RES restarts, robots can hit reservation errors, old reservations can get stuck, and totes Mantises already deposited can still show as on the Mantis, which can bring the site down [#9877] [#9882] [#9887]
- *(3.4.0)* *(To Do)* The Flo Tote Detail screen doesn't show workstation tracking [#9484]
- After converting multi-compartment totes to 1-compartment, empty 1-compartment totes often aren't brought to decant workstations [#8667]
- Robots can still lose their 4G connection now and then [#9259] [#9420]
- Some robots can reboot after a Wormhole crash [#9155] [#9349] [#9418]
- Robots can sometimes stay offline after a short 4G drop until they're power cycled [#8313] [#8199] [#8411]
- Robots with a 0% battery can't be initialized [#9143]
- Ants can sometimes form 4-way gridlocks [#8109]
- An Ant's battery level can jump up or down when it connects to or leaves a charger [#8383]
- Old robot logs aren't always cleaned up, so a robot's SD card can fill and stop saving new logs [#8995] [#9712]

## 🚀 Deployment notes
- **New robot firmware?** YES
- **New Flo APK?** YES (TBD)
- **New backend services:** RGMax, USAM
- **Updated backend services:** ACAR, ADAS, AMS, AVS, CRS, CTB, DPS, GAS, IMS, IOCS, ITS, LM, MOM, POFS, POP, PUT, RAP, RAS, RCS, RES, RGADO, RGZ, RMS, RSS, RVS, SRS, SSS, SVS, TOM, USA, WDS
- **Database migrations:** NONE
- **Helm configuration changes:**
  - *(Testing)* Add the seven new Auto-dismiss and Tote Induction permission labels and `flo-robot-manual_tasks` to USA and assign them to roles before deploying Flo [#7565] [#9802]
  - *(Tested)* Set `rqs.enabled: false` in `releases/3.3.0.yaml` to retire RQS [#9613]
  - *(To Do)* At Locust Grove, after the deleted EMQX debug logs are purged, recreate the four Loki MinIO volumes at 160Gi one at a time, waiting for each to fully recover before starting the next [#10449]
  - *(Testing)* Rename `message-redis` to `redis-analytics` for POP and PUT [#9687]
  - *(In Review)* Deploy the support tickets namespace in Puls (SSS, RGZ, RGADO, RGMax, support store, and broker) and POFS with its store at each site, and run the storage-container script for each site's files [#10146]
  - *(To Do)* Give each support gateway its own identity in Zendesk, Azure DevOps, and Maximo, and test support tickets end to end before enabling them for customers [#10147]
  - *(To Do)* Before serving the first customer site, restrict Zendesk ticket files to signed-in users and set the support storage alerts in Puls; the first customer site starts with Zendesk once its users are managed in Puls [#10148]
  - *(To Do)* Load each site's users, roles, and permissions into Puls, then cut over the site's USA, `auth-emqx`, web Flo, and Android Flo APK together [#9798]
  - *(To Do)* Give each site's authentication broker a public name and trusted certificate, and point Flo web and Android at it, so operators can sign in [#10367]
- **Downtime requirements:** 4 hours full system downtime
