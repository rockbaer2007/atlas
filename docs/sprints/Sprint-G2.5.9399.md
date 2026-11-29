# Sprint G2.5.9399 - Authenticated plugin sidebar launch

2026-11-29. ATLAS App 0.1.336; ATLAS Runtime integration 0.1.307.
The user explicitly authorizes .193 for installation and testing.

## Change

The frontend integration serves a stable sidebar launcher. It uses the signed-in
HA frontend's native Supervisor WebSocket calls to resolve the current app
Ingress path, create the Ingress session and renew expired sessions. Only then
does it load the active plugin through the existing server-side launch route.
Renewal does not reload the plugin or discard unsaved editor work. Requests and
returned paths are constrained; HA access tokens are never read, persisted or
included in plugin URLs. Permission failures stay failures.

Hub and Administration generate the same stable URLs for all six plugins.
App slug detection works from both the normal HA app entry and the nested
launcher. A manually entered slug remains available. Standalone addresses,
mapped ports and reverse-proxy prefixes are retained. Generic Admin plugin
navigation now retains the Ingress prefix instead of resetting to the HA root.
Existing dashboard IDs and URLs are not silently rewritten: replace only the
URL of the desired Webpage dashboard using the sidebar dialog.

## Safeguards and live test

PC source archives and the original ten deployment files are retained under
M:/backups/atlas-sidebar-ingress-20261129 and adjacent source archives. A fresh
full HA backup completed before changes: Custom backup 2026.11.3, ID 3d8f03f2,
2026-11-29 16:35 Europe/Berlin, 314.39 MB. HA settings/history, local apps,
share/media/SSL and all installed apps are included.

The exact new frontend files were tested on the existing .193 App backend
0.1.335 and HA 2026.11.3 on port 80. Its running backend version was not
rewritten. The new static integration files are installed without altering
integration options or requiring a restart for this static-file test.

The separate non-admin-only sidebar dashboard ATLAS Pluginstart Test opened
Icon Library directly without first opening ATLAS, and loaded 7,447 icons.
Card Editor, File Studio, Automation Exporter, Terminal and Icon Studio also
opened through the same launcher. No terminal command or user file edit was
performed in those plugins. Returning through Hub, the app slug was detected
and all six stable URL/YAML outputs were checked. The dashboard is retained as
an example and points to Icon Library. Existing dashboards remain unchanged.

Shared plugin-management and project API snapshots compare equal before and
after all live tests. No connection credentials or user project records were
written. Session expiry/renewal and permission failures are exercised with
automated native-API contract tests; a forced live session expiry is not claimed.

## Verification and distribution

- pnpm build; syntax checks for Admin, Hub and status demo passed.
- 431 Home Assistant package tests, 43 app/preservation/package checks and
  38 frontend checks passed, including seven new Ingress launch tests.
- Linux tests: two platform-independent checks passed; 15 Linux-only tests
  are skipped on Windows and are included in the existing Linux CI job.
- Local Docker build unavailable: Docker Desktop's Linux daemon is not running.
- Canonical source package and the separate add-on mirror pass byte comparison.
- User guide and README updates cover DE/EN/FR; documentation builds and
  publication are tracked separately in ugso-opensource-docs.

Standalone plugin source repositories and versions are unchanged by this sprint.

## Regular release update on .193

After publication, HA's normal app update offered 0.1.336. Its optional backup
of 0.1.335 was enabled in addition to the earlier full backup. HA completed the
container build/update and shows installed/latest 0.1.336. The runtime API
reports version 0.1.336 and status ok. All six plugin starts were repeated
successfully with that installed release, without terminal commands or project
writes. Shared plugin-management and project snapshots still compare equal to
the original pre-test snapshots. The Admin sidebar dialog was separately checked
with an explicit app slug; all six YAML blocks use the stable launcher URL.

The source release and App repository are published with ZIP assets. The DE/EN/FR
frontend/plugin guides are published on both documentation domains. The retained
test dashboard points to Icon Library. No production-system settings were changed.

## Subsequent authorized production migration on .197

On 2026-11-29 the user explicitly authorized installation and URL migration on
.197, HA 2026.11.3 on port 8123, after updating ATLAS App to 0.1.336.
A new local full backup completed and was checked: 7.46 GB, ID 16decaf0,
2026-11-29 17:20 Europe/Berlin; HA, all 29 apps, media, share and SSL included.
Rollback URLs and non-secret UI preferences are also retained locally.

ATLAS Runtime 0.1.307 was installed through Marketplace from release v0.1.336,
configured for the existing runtime, and HA was restarted. Only the URL fields
of the four existing Webpage dashboards were changed: ATLAS Icon Bibliothek,
ATLAS Icon Studio, ATLAS Studio (File Studio) and ATLAS Terminal. Names, paths,
icons, access permissions, visibility and sidebar group configuration were kept.

All four launches passed after independent page loads. Icon Library opened
without first visiting the main ATLAS App after the HA restart, resolving the
old 401, and loaded 7,447 MDI icons. Existing Icon Studio settings and three
icons remained. File Studio preferences were compared and its 311/302 px pane
widths restored through UI controls. Terminal font size was restored to 19 px;
the existing access token was transferred between browser origins only after
explicit user approval, without disclosing or recording it. Both were verified
after reload. No shell session or command was run, and no forced live session
expiry is claimed. Temporary comparison/installation tabs were closed.

README DE/EN and the DE/EN/FR frontend/plugin guides record this additional
test separately from the earlier six-plugin .193 qualification. This is a
documentation-only update; package and integration versions stay unchanged.
