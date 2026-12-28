# Upcoming Release

There's a new release that will be ready soon! These release notes are **incomplete** and **subject to change**.

## 🔥 Hotfix v3.2.4.3 [#10206]
<div class=h2Subtitle>
2026.12.30
</div>

### 🪲 Bug fixes
- *(Testing)* Loaded Mantises no longer receive duplicate extract tasks and stall idle, and a Mantis left stuck by a duplicate task now stores its tote and resumes work without a manual clear [#10106] [#10107]
- *(Testing)* A loaded Mantis that picked up a tote from a P&D now stores it on an open shelf in its own bays when none of its suggested storage locations are in those bays, instead of sitting idle until manually cleared [#10085] [#10086]
- *(Testing)* Mantises now recover on their own and take new work when a P&D extract is cancelled or fails before pickup, or when the reserved tote is blocked, instead of sitting idle until manually cleared [#9859] [#9860]

### 🚀 Deployment notes
- **Updated backend services:** MOM
- **Downtime requirements:** NONE
