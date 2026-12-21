# Upcoming Release

There's a new release that will be ready soon! These release notes are **incomplete** and **subject to change**.

## 🔥 Hotfix v3.2.4.1 [#9866]
<div class=h2Subtitle>
2026.12.21
</div>

### 🪲 Bug fixes
- *(In Review)* One robot with a corrupt task no longer makes the whole fleet show offline in Flo, and that robot shows a red icon and "Corrupt task" on the Robot Detail screen [#9809] [#9853] [#9867]
- *(Tested)* Storage Ants no longer drop ordinary storage totes at P&Ds served only by Mantises in tote migration; if no Mantis is in storage, the putaway Ant waits at its rest spot until one is available [#9664] [#9673]
- *(Tested)* The whole system no longer slows down for a moment when Mantis tasks start at large sites [#9801]
- *(Testing)* The whole system no longer slows down when CTS checks which containers a robot can reach [#9868]

### 🚀 Deployment notes
- **New Flo APK?** YES (vTBD)
- **Updated backend services:** CTS, RMS, RVS, TOM
- **Downtime requirements:** 30 minutes full system downtime
