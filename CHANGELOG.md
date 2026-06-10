# CHANGELOG

All notable changes to SunRight Exchange will be noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-05-30

- Hotfix for the easement calculation bug introduced in 2.4.0 where parcels with curved lot lines were returning negative kWh impact values — turned out to be a sign error in the LiDAR normal vector math, not a data issue like I originally thought (#1337)
- Fixed title integration webhook timing out on Maricopa County's recorder API, which apparently changed their auth flow sometime in April without telling anyone

---

## [2.4.0] - 2026-04-11

- Overhauled the shading analysis pipeline to handle LiDAR point clouds with density below 4 pts/m² — a lot of rural municipality datasets were just silently failing before and we were returning stale cached results (#892)
- Installers can now attach proposed structure dimensions directly to a shade dispute filing instead of uploading a separate PDF, which honestly should have been there from the start
- Added support for HOA covenant cross-referencing when generating easement valuation reports; it pulls from the parcel record metadata but you still have to manually verify covenants recorded before 1987 in most counties
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Minor fixes
- Patched an edge case in the pergola offset calculation that was undercounting shadow throw by about 8% for structures taller than 4.5m during winter solstice angles — caught this because a contractor in Tucson ran the numbers against his own pyranometer data and emailed me a spreadsheet (#441)
- The municipality-tier bulk parcel import now correctly handles ESRI Shapefile projections other than WGS84; this was silently warping coordinates in some imports which I feel bad about in retrospect

---

## [2.3.0] - 2025-09-17

- Launched the commodity-style easement trading board — homeowners can now post, bid on, and transfer solar access easements with automated kWh-impact pricing pulled from the analysis engine; this was the big one
- Integrated with two title insurance APIs (one of which I can't name yet for contractual reasons) so easement transfers can be flagged for underwriter review without leaving the platform
- Baseline solar irradiance data updated to NSRDB 2024 TMY dataset for all supported regions; older estimates were running a little low for the Southwest
- Rewrote the parcel boundary renderer — the old one had been carrying some embarrassing debt since the prototype