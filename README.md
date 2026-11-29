# ATLAS Framework

## Home Assistant frontend integration

ATLAS **0.1.312** includes the optional **ATLAS Runtime 0.1.306** custom integration.
Add `https://github.com/rockbaer2007/atlas` as a HACS custom repository of type
**Integration**, download it, restart Home Assistant and add **ATLAS Runtime**
under Settings > Devices & services. Enter the browser-accessible base URL of
your existing ATLAS App/Add-on, Docker or Linux runtime.

The integration adds an administrator-only `ATLAS Runtime` sidebar panel with
Hub, Card Editor and Administration links. It embeds the existing runtime and
does not forward Home Assistant authentication. Keep the same runtime address
to retain browser projects and encrypted ATLAS settings. HACS installs only
`custom_components/atlas_frontend`; it does not install the Node backend or
external plugins. The existing add-on Ingress entry remains separate.

Manual installation: back up HA and copy only `custom_components/atlas_frontend`
to the corresponding HA configuration directory, then restart and configure.
Do not replace any existing custom component directory without backing it up.
Use HTTPS runtime hosting when HA uses HTTPS; HTTP embedding is blocked by
browsers. A reverse proxy must preserve the runtime base path and allow framing
from the HA origin. The HA panel's admin requirement does not secure direct
access to an external ATLAS server.

Full [DE/EN/FR setup and update guide](https://opensource.ugso-software.de/projects/atlas/frontend).

Since 0.1.300, Plugin Manager can share repository metadata and activation state
through the existing ATLAS server. Open the original App/Ingress Administration,
preview **Adopt local state**, then explicitly back up and adopt. Existing browser
data remain intact; conflicts keep server values by default. Credentials, editor
projects and external plugin settings are not part of this migration.

## ATLAS Terminal plugin

The optional [ATLAS Terminal plugin](https://github.com/rockbaer2007/atlas-terminal-plugin)
provides an ANSI-colored browser terminal with adjustable font size, optional
server-configured SSH, and selectable Oh My Posh themes for local Bash sessions.
It loads `MesloLGMNerdFontMono-Regular.ttf` and
`MesloLGMNerdFontMono-Bold.ttf` from Home Assistant `/local/fonts/` (or `/local/`),
so clients do not need a local font installation. Place them in `/config/www/fonts/`
or directly in `/config/www/`. The terminal is disabled by default. See
[`atlas-plugins/terminal/README.md`](atlas-plugins/terminal/README.md) for setup
and security requirements.

ATLAS is a modular TypeScript framework focused on stable architecture,
explicit contracts and long-term maintainability.

Current focus:

**Home Assistant App/Add-on and Plugins**

ATLAS ships Administration, Plugin Hub and the Home Assistant Card Editor as its
built-in reference plugin. File Studio, Terminal, Automation Exporter / Editor
and other independently maintained plugins are installed and updated through
their own repositories. The current Home Assistant App/Add-on package is
`0.1.303`.

File Studio displays its active filesystem permissions in a compact, regular-weight
notice. Each approved path has its own color so paths such as `/config/www`,
`/addons` and `/parent-of-config` are easy to distinguish.
It can preview ZIP, TAR, TAR.GZ and TGZ archives, extract supported content
safely, or extract one selected file without unpacking the rest.

Administration and Plugin Hub share the saved DE/EN/FR language preference,
including when the two surfaces run on different ports.

The Plugin Hub opens one active plugin directly, shows a selection when several
plugins are active and keeps capability plus sidebar URL details collapsed by
default. Card Editor, Administration and plugin asset URLs can run through the
ATLAS app route so Home Assistant Ingress and remote browsers do not have to
reach the separate local development ports directly.

### Home Assistant sidebar links for plugins

Starting with App/Add-on `0.1.236`, the sidebar helper generates a stable
plugin launch URL on port `4176`, for example
`http://<ATLAS_HOST>:4176/launch/atlas.plugin.file-studio`. If you already added
a plugin to the Home Assistant sidebar, reopen the sidebar dialog in ATLAS,
copy the newly offered **URL**, and replace the old `url` in that plugin's
`panel_iframe` configuration. Alternatively, copy and replace the complete
YAML block. Restart Home Assistant to reload the sidebar configuration. The
Home Assistant sidebar path itself does not change; the app's port `4176` must
be reachable by the browser displaying Home Assistant.

ATLAS Automation Exporter / Editor is available as a GitHub-installable plugin
at version `0.1.25`. It can analyze `/config/automations.yaml` or uploaded YAML,
show highlighted automation details, detect modern `action:` service calls and
export selected automations with timestamped filenames.

---

# Documentation

* `ATLAS.md` - project identity and principles
* `ROADMAP.md` - strategic roadmap
* `SPRINTS.md` - sprint overview
* `SNAPSHOTS.md` - release snapshot overview
* `docs/project/STABILIZATION_REVIEW.md` - G2.5 stabilization review
* `CONTRIBUTING.md` - contribution process
* `SECURITY.md` - security policy
* `docs/adr` - architecture decision records
* `docs/project` - project specifications

---

# Development

Install dependencies:

```sh
pnpm install
```

Run quality gates:

```sh
pnpm check
pnpm build
pnpm test
```

Run the combined local app preview:

```sh
pnpm build
pnpm start:app
```

Open:

* App status: `http://127.0.0.1:4176/app`
* App health: `http://127.0.0.1:4176/health`
* Administration: `http://127.0.0.1:4175/`
* Home Assistant Card Editor: `http://127.0.0.1:4174/`
* Plugin Hub and installed plugin routing: `http://127.0.0.1:4176/`

Build and run the standalone Docker preview:

```sh
pnpm docker:build
pnpm docker:up
```

The container binds the app surfaces through `ATLAS_HOST=0.0.0.0` and exposes
ports `4176`, `4175` and `4174`. Set `ATLAS_INSTANCE_ID` when a server,
Docker host or later Home Assistant App/Add-on package needs a deliberate
stable Administration identity.

The packaged-app distribution path is documented in
[`docs/deployment/ATLAS_APP_DISTRIBUTION.md`](docs/deployment/ATLAS_APP_DISTRIBUTION.md).
It keeps standalone Docker first, then derives the Home Assistant App/Add-on
and Linux VM/LXC installer from the same runtime contract.

---

## License

MIT License. See [LICENSE](LICENSE).

---

© ATLAS Framework

## Shared plugin layout

### Standard-Terminalprompt ab App 0.1.337

Lokale Linux-Sitzungen zeigen den echten Benutzer, den kurzen Hostnamen des ATLAS-Containers und das aktuelle Verzeichnis, etwa `root@container:/config#`. `#` kennzeichnet root, `$` normale Benutzer; das Home-Verzeichnis erscheint wie üblich als `~`. Die feste Beschriftung „atlas“ entfällt. Ausgewählte Oh-My-Posh-Themes und SSH-Zielsysteme behalten ihren eigenen Prompt. Gespeicherte Einstellungen und Zugangstokens bleiben erhalten. Das Container-Dateisystem und seine Freigaben werden dadurch nicht erweitert.

Praxistest **29.11.2026, .193 / HA 2026.11.3 (Port 80)**: Das reguläre App-Update auf 0.1.337 und ein zusätzlicher App-Neustart sind geprüft. Benutzer und Container-Hostname stimmen mit `id` und `hostname` überein; der sichtbare Prompt folgt dem Wechsel zwischen `/` und `/config`. Vorherige Vollsicherung und Einstellungen bleiben erhalten.

### Standard terminal prompt from App 0.1.337

Local Linux sessions show the actual user, the ATLAS container's short hostname and the current directory, such as `root@container:/config#`. `#` identifies root, `$` other users; the home directory appears as `~`. The fixed “atlas” label is removed. Selected Oh My Posh themes and remote SSH systems retain their own prompt. Saved settings and access tokens are preserved. Container filesystem access and mounts are unchanged.

Live test **2026-11-29, .193 / HA 2026.11.3 (port 80)**: The regular App update to 0.1.337 and a further App restart passed. User and container hostname match `id` and `hostname`; the visible prompt follows directory changes between `/` and `/config`. The prior full backup and existing settings are retained.

### Invite standard du terminal à partir de l’App 0.1.337

Les sessions Linux locales affichent l’utilisateur réel, le nom court du conteneur ATLAS et le répertoire courant, par exemple `root@container:/config#`. `#` indique root, `$` les autres utilisateurs ; le répertoire personnel apparaît sous la forme `~`. Le libellé fixe « atlas » disparaît. Les thèmes Oh My Posh sélectionnés et les systèmes SSH distants conservent leur propre invite. Les réglages et jetons enregistrés sont conservés. Les accès au système de fichiers du conteneur et les montages restent inchangés.

Test réel **29/11/2026, .193 / HA 2026.11.3 (port 80)** : la mise à jour normale de l’App vers 0.1.337 et un redémarrage supplémentaire ont réussi. L’utilisateur et le nom du conteneur correspondent à `id` et `hostname` ; l’invite suit les changements entre `/` et `/config`. La sauvegarde complète préalable et les réglages existants sont conservés.

Terminal 0.1.11, File Studio 0.1.53, Icon Library 0.1.10 and Icon Studio 0.1.18 share a compact full-width shell: Auto/Light/Dark theme controls, Plugin Hub and DE/EN/FR on the right. Existing settings are preserved. File Studio can hide its tree and file list independently; an explicitly saved width limit remains respected.

Icon Library defaults to “All available HA icon sets” and searches bundled MDI, saved collections, supported static files in approved `/config/www/` paths and reachable HA adapters offering an icon list. Icon set, search and source fields sit side by side on larger screens. Sets without a list or inaccessible from this window cannot be discovered automatically. Clicking copies the complete icon code. Local HTTP pages use a copy fallback; if the browser blocks both methods, the selected code is offered for manual copying.

## Direkter Plugin-Start mit Ingress ab 0.1.336

Mit **ATLAS App 0.1.336** und **ATLAS Runtime Integration 0.1.307** können Plugins direkt aus der HA-Seitenleiste geöffnet werden. Ein vorheriger Aufruf der ATLAS-Hauptseite ist nicht mehr nötig. Der Starthelfer verwendet deine bestehende HA-Anmeldung, erfragt die aktuelle Ingress-Adresse und stellt die Sitzung vor dem Laden des Plugins her. Er erneuert abgelaufene Sitzungen, ohne den offenen Plugin-Editor neu zu laden. HA-Zugangstokens werden weder in die URL geschrieben noch an Plugins weitergegeben.

**Praxistest am 29.11.2026 auf .197, HA 2026.11.3 (Port 8123):** Nach einer geprüften Vollsicherung (7,46 GB), der Marketplace-Installation von ATLAS Runtime 0.1.307 und einem HA-Neustart wurden die bestehenden Einträge **ATLAS Icon Bibliothek**, **ATLAS Icon Studio**, **ATLAS Studio** (File Studio) und **ATLAS Terminal** auf die neuen URLs umgestellt. Alle vier Direktstarts bestanden auch nach erneutem Laden. Die Bibliothek öffnete ohne vorherigen ATLAS-Aufruf, statt des bisherigen 401-Fehlers, und lud 7.447 MDI-Icons. Namen, Dashboard-Pfade, Zugriffsrechte und geprüfte Einstellungen blieben erhalten. File-Studio-Spaltenbreiten und Terminal-Schriftgröße wurden am neuen Browser-Ursprung wiederhergestellt; das vorhandene Terminal-Token wurde mit ausdrücklicher Nutzerfreigabe übernommen. Im Terminal wurde kein Befehl ausgeführt; ein erzwungener Sitzungsablauf war nicht Teil dieses Praxistests.

## Direct Ingress plugin launch from 0.1.336

**ATLAS App 0.1.336** and **ATLAS Runtime integration 0.1.307** let plugins open directly from the HA sidebar without first opening the main ATLAS page. The launcher uses your existing HA sign-in, resolves the current Ingress address and establishes the session before loading the plugin. It renews expired sessions without reloading an open plugin editor. HA access tokens are never placed in URLs or forwarded to plugins.

**Live test on 2026-11-29 on .197, HA 2026.11.3 (port 8123):** After a verified full backup (7.46 GB), installing ATLAS Runtime 0.1.307 through Marketplace and restarting HA, the existing **ATLAS Icon Bibliothek**, **ATLAS Icon Studio**, **ATLAS Studio** (File Studio) and **ATLAS Terminal** entries were switched to the new URLs. All four direct launches passed again after reloading. The library opened without first opening ATLAS, resolving the previous 401 error, and loaded 7,447 MDI icons. Names, dashboard paths, permissions and checked settings were retained. File Studio column widths and Terminal font size were restored at the new browser origin; the existing Terminal token was transferred with explicit user approval. No terminal command was executed; forced session expiry was outside this live test.

## Ouverture directe des plugins avec Ingress à partir de 0.1.336

**ATLAS App 0.1.336** et **l’intégration ATLAS Runtime 0.1.307** permettent d’ouvrir les plugins depuis la barre latérale HA sans ouvrir ATLAS auparavant. Le lanceur utilise votre connexion HA existante, recherche l’adresse Ingress actuelle et établit la session avant de charger le plugin. Il renouvelle les sessions expirées sans recharger un éditeur ouvert. Aucun jeton d’accès HA n’est placé dans les URL ni transmis aux plugins.
