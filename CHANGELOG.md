# Changelog

All notable changes to the ATLAS Framework will be documented in this file.

The format is based on **Keep a Changelog** and the project adheres to **Semantic Versioning (SemVer)**.

## [Unreleased]

- App0.1.337: replace the fixed local terminal label with the real Linux user, hostname and current directory; preserve Oh My Posh, SSH prompts and existing settings.

- App0.1.328: isolate shared Editor drafts per tab, keep reload/duplicated-tab recovery sources separate, expose explicit draft selection in DE/EN/FR and preserve the legacy shared draft without rewriting it. Report local save failures instead of silently losing recovery state.

- App0.1.327: keep Cancel stationary when worker progress changes and the Apply action becomes available.
- App0.1.326: allow selecting the identical HACS file again immediately after cancelling a worker, without a page reload.
- App0.1.325: enforce fixed HACS import budgets before reads and CRC work; validate in a terminable worker with Cancel, 15-second timeout and explicit checked-package adoption. Late/cancelled results cannot replace drafts. Existing stored data is preserved.
- App0.1.324: reject multiple embedded HACS projects/scripts before selection, align all package/Editor script identities and require approved readiness before actual Editor adoption. Preserve valid JSON/YAML, root/dist layouts and legitimate custom-element derivation from one-word script filenames. Existing stored data is unchanged.
- App0.1.323: report failed HACS ZIP verification as the primary blocker. File/content checks remain unverified instead of inventing missing files from a discarded inventory. Keep genuine missing-file diagnostics for verified ZIPs and preserve rejected imports' Editor state.
- App0.1.322: validate stored ZIP CRC32 and header/directory consistency before HACS import, including README/locales/extra files. Reject corrupt or unsupported archives before Editor adoption while preserving valid literal names and existing data. CRC32 is a corruption check, not authenticity verification.
- App0.1.321: check HACS package/import titles using package identity, preserving empty first Entity names and outer whitespace. Original archives pass 112/112 unchanged; missing or mismatched manifest names remain rejected. Existing data is not rewritten.
- App0.1.320: preserve explicit Entity names literally, including empty/whitespace-only strings and outer spaces/tabs. Source-based JSON/YAML, Editor draft, Card package and HACS regressions close the normalization test gap; existing stored data is unchanged.
- App0.1.319: retain standalone Conditional structure and Entity names during actual Expert field conversion, draft reload and export, including JSON/YAML and HACS. Existing stored data is unchanged; recover previously lost content from its original source/backup.
- App0.1.318: use the actual import parser for artifact previews, rejecting unsupported nested Markdown and invalid package content before editor state changes. Supported raw JSON/YAML Entity and Conditional cards are recognized structurally. Existing data is unchanged; Markdown editing is not added.
- App0.1.317: preserve complete nested Conditional data and reject missing/invalid numeric bounds during import and HACS readiness. Existing data is unchanged; previously lost bounds require the original source.

- App0.1.316: preserve Bubble CSS strings through single/nested YAML/JSON and HACS roundtrips; use the native HA wrapper for styled root Cards so parent UIX/Card-Mod styles participate in the standard rendering lifecycle. Existing stored data is unchanged; regenerate scripts and recover previously lost CSS from the original source.

- App0.1.315: preserve imported card_mod/uix/uix_style mappings structurally in YAML/JSON, HACS packages and scripts; apply UIX export conversion consistently without overwriting existing UIX blocks or assigning styles to other cards sharing an entity.

- App0.1.314: align HACS readiness with supported YAML/JSON content and reimport; rename the format check to package-format-supported. Keep JSON envelopes and runtime/locales layout unchanged.
- App0.1.313: preserve Mushroom primary/secondary text, icon and color/icon_color templates through JSON/YAML imports, single-card conversion and exports. YAML block scalars retain meaningful whitespace; existing stored data is unchanged.
- App0.1.312: File Studio trash/history default to persistent installation data. Adopt accessible legacy stores once without overwriting conflicts; retain original sources and provide a pre-update helper for old containers. Preserve custom/Linux paths. Already discarded container data still requires a backup.
- App0.1.311: new Card exports share a deterministic package marker across script and locales; mixed or unmarked language files trigger the repair notice and are excluded from translations. Existing exports and stored data remain unchanged; this is a consistency check, not a signature.
- App0.1.310: newly exported Cards check selected locale files and show a built-in EN/DE/FR repair notice when declared files are missing or unreadable; preserve fallback rendering and stored data.

- Resolve nested File Studio roots such as `/config/www` before `/config`, fixing community icon scans and reads from approved subdirectories.
- Bump the Home Assistant App to `0.1.284` for precise File Studio root selection.
- Remove the `ATLAS` prefix from Plugin Manager tabs and detect repository updates for plugins previously imported from package files.
- Bump the Home Assistant App to `0.1.283` for Plugin Manager tab and external update detection fixes.
- Keep large external plugin package contents on the ATLAS server instead of duplicating them in browser storage; compact legacy imported plugin records on load.
- Bump the Home Assistant App to `0.1.282` for the imported-plugin storage quota fix.
- Show external plugin update progress and errors beside the action that started them; disable the button while the package is being fetched and installed.
- Forward short-lived File Studio to Icon Studio handoff tokens through the plugin launch route.
- Bump the Home Assistant App to `0.1.280` for direct File Studio / Icon Studio file handoff.
- Add a complete French Card Editor interface, persist the FR selection across ATLAS surfaces, and release the Card Editor as `0.2.0-alpha.94`.
- Bump the Home Assistant App to `0.1.279` for the French Card Editor language.
- Standardize plugin headers with a plain `Plugin Hub` button beside language controls in the upper-right and align their theme colors and button styling.
- Bump the Home Assistant App to `0.1.278` for consistent plugin navigation and header styling.
- Standardize every ATLAS navigation button that returns to the Plugin Hub to the label `Plugin Hub`.
- Bump the Home Assistant App to `0.1.277` for the Plugin Hub navigation label update.
- Fetch GitHub plugin repositories through ref-qualified raw URLs so catalog updates are not hidden by stale branch URL caches.
- Bump the Home Assistant App to `0.1.276` for the GitHub repository update-check fix.
- Move Plugin Manager update checks beside package import and plugin creation, show available versions in installed-plugin tabs, and allow updates directly from each plugin tab.
- Bump the Home Assistant App to `0.1.274` for the Plugin Manager update workflow.
- Bump File Studio to `0.1.48` to match its published plugin metadata and the Home Assistant App to `0.1.273`.
- Keep the Administration runtime and release-readiness groups independently collapsible, and align File Studio's runtime package version with its published plugin version so updates compare correctly.
- Highlight Jinja control keywords (`if`, `elif`, `else`, `endif`), `set`, and logical operators (`and`, `or`, `not`) with theme-aware colors in File Studio.
- Highlight `states`, `float`, `map` and `round` within template expressions in File Studio.
- Apply YAML comment, number and string colors directly so they remain visible with both CodeMirror themes.
- Add theme-aware YAML colors for comments, strings, numbers and Home Assistant states; highlight SQL keywords in YAML block scalars and template delimiters.
- Add full French UI support to the Automation Exporter / Editor and its plugin catalog metadata.
- Fall back to bundled plugin assets when a persistent plugin folder is missing a requested file, preventing broken File Studio toolbar icons.
- Replace File Studio toolbar PNGs with local SVGs and preserve binary external-plugin assets through Base64 packaging.
- Bump the framework to `0.2.0-alpha.86`, Home Assistant App to `0.1.265`, Automation Exporter / Editor to `0.1.25` and File Studio to `0.1.41`.
- Apply the shared saved language preference when opening the Card Editor and Automation Exporter; preserve URL overrides and fall back to English for unsupported French UI.
- Extend generated plugin packages with a localized README covering metadata, capabilities, included files, installation, publishing and development; allow downloading that documentation separately.
- Bump the framework to `0.2.0-alpha.85`, Home Assistant App to `0.1.263` and Automation Exporter / Editor to `0.1.24`.
- Add French UI support to ATLAS Terminal and the main File Studio controls.
- Update the independent Terminal plugin to `0.1.7` and File Studio to `0.1.40` with French catalog metadata.

- Keep DE/EN/FR language buttons in one row and give the French Plugin Manager launch button enough height for its longer label.
- Share the saved DE/EN/FR language preference between Administration and Plugin Hub across app ports, while keeping per-URL language overrides.
- Complete French entries for all current Administration and Plugin Hub translation keys, persist the locale, and explain plugin-text fallback.
- Exercise live Home Assistant entity updates through the themed Renderer surface binding, and announce rendered status accessibly while escaping dynamic HTML.
- Remove real-host external-plugin installation verification from the roadmap backlog as requested.
- Activate `@atlas/devtools` with a read-only summary API for Foundation diagnostic reports.
- Replace Foundation, Kernel and event no-op placeholder tests with contract coverage.
- Highlight the selected Plugin Manager tab with an orange border.
- Open a concise GitHub issue form for debug reports and keep the full reviewed report available through the Copy report button, avoiding oversized issue URLs.
- Refresh the Terminal plugin icon with the ATLAS overlay badge.
- Add automatic tabs for installed plugins, switch to a selected plugin on install, and remove oversized preview images from manager repository listings.
- Stack the Plugin Manager and access policy, reduce the manager panel's stretched height, and give runtime links more space with regular-weight URLs.
- Remove stale plugin staging directories when uninstalling a plugin, and keep the Plugin Manager launcher button compact in tall grid rows.
- Keep the current Runtime package parser in the Home Assistant Add-on build context and deduplicate identical paths again on the server before staging.
- Deduplicate identical plugin package file paths before staging installation, with a clear error for conflicting duplicates.
- Normalize published `atlas.plugin.package` repository packages so external plugins install alongside Runtime-envelope packages.
- Keep repository plugin install progress and errors visible inside the Plugin Manager dialog; clarify its inherited Administration language.
- Accept Home Assistant Core's actual ingress proxy address for repository plugin installation.
- Allow requests from Home Assistant's Ingress proxy to install repository plugins, and show the server's installation error when a package cannot be saved.
- Preserve the Home Assistant Ingress base path when generating app surface links, preventing `/editor` redirects from escaping Ingress and returning a Home Assistant 404.
- Ask whether plugin-specific browser settings should be kept or deleted during uninstall.
- Keep the Plugin Manager launch button compact and wrap its label cleanly onto two lines.
- Add a dedicated Plugin Manager for installation, activation, updates and removal.
- Install and update repository packages in persistent server storage, and remember removed plugin folders across Atlas updates.
- Ship only the Home Assistant Card Editor as the built-in reference plugin; install the other plugins independently.
- Give ATLAS Terminal a branded icon.
- Keep Plugin Hub status badges compact when a plugin has no icon.
- Include manually imported plugin packages in the Plugin Hub catalog and show a clear state if no launch page is available.
- Add a bilingual Administration plugin generator for starter install packages and repository catalog files.
- Refresh the File Studio tree after upload without automatically opening the uploaded file or archive.
- Save File Studio uploads to the currently selected folder, including after an upload conflict prompt.
- Show the 64 MiB upload limit and direct oversized files to the Samba add-on without attempting upload.
- Upload File Studio files as binary data up to 64 MiB, avoiding JSON body limits.
- Snapshot selected upload files before opening dialogs so browser permissions remain valid.
- Keep File Studio confirmation prompts above archive previews.

### Added

- File Studio can preview and safely extract `.tar`, `.tar.gz` and `.tgz` archives, including selected files.
- File Studio can safely extract one selected file from a ZIP archive.
- Restyle the File Studio access note with regular, smaller text and distinct colors for each path.
- Start local terminal sessions at the filesystem root (`/`) instead of `/app`.
- Use Home Assistant's native `ha banner --no-wait` command when opening the local terminal, including IP addresses, OS/Core versions, and URLs.
- Prevent the default Atlas shell prompt from overriding Oh My Posh in themed terminal sessions, keeping the cursor at the end of the prompt.
- ATLAS Terminal loads regular and bold Meslo LGM Nerd Font Mono files from Home Assistant `/local/fonts/` or `/local/`.
- Update the ATLAS Terminal plugin to `0.1.5` and the Home Assistant App/Add-on to `0.1.214`.
- Update the ATLAS Terminal entry in Administration to version `0.1.4` and list its Oh My Posh theme support.
- ATLAS Terminal can select Oh My Posh themes from the UGSo fork for local Bash sessions.
- ATLAS Terminal prefers Meslo LGM Nerd Font Mono when installed on the browser computer, enabling Oh My Posh glyphs in the web terminal.
- The Home Assistant add-on image includes a pinned Oh My Posh binary and Bash for themed terminal sessions.
- Standalone ATLAS Terminal plugin is updated to `0.1.4`.
- Home Assistant App/Add-on package is updated to `0.1.211` and ATLAS framework to `0.2.0-alpha.79`.
- ATLAS Terminal now has a German/English toolbar link back to the Plugin Hub.
- The standalone ATLAS Terminal plugin is updated to `0.1.2`.
- Home Assistant App/Add-on package `0.1.210` includes the Hub navigation link.
- ATLAS framework and Home Assistant package now identify as `0.2.0-alpha.78`.

- Home Assistant Add-on `0.1.209` grants the local Terminal session the
  Supervisor `manager` role, fixing `ha core check` failures caused by
  insufficient permissions.
- ATLAS framework and Home Assistant package now identify as `0.2.0-alpha.77`.

- ATLAS Terminal is now registered in the Administration plugin manager and can
  be opened from the Administration sidebar-plugin dialog.
- Home Assistant App/Add-on package `0.1.208` includes the Terminal plugin in
  the Administration catalog and updates the add-on changelog.
- ATLAS framework and Home Assistant package now identify as `0.2.0-alpha.76`.
- Home Assistant Add-on terminal images now include the official `ha` CLI;
  local terminal sessions receive the Supervisor token for commands such as
  `ha core check`. SSH sessions do not receive this token.
- ATLAS framework and Home Assistant package now identify as `0.2.0-alpha.75`.
- Home Assistant App/Add-on package `0.1.207` enables the Supervisor API for
  the opt-in terminal.
- ATLAS Terminal remembers the access token locally in the browser and allows
  users to forget it; it is sent only when connecting.
- ATLAS framework and Home Assistant package now identify as `0.2.0-alpha.74`.
- Home Assistant App/Add-on package `0.1.206` includes persistent local token
  entry for the Terminal plugin.
- ATLAS Terminal plugin adds an authenticated local PTY and optional
  server-configured Home Assistant SSH session with ANSI colors and adjustable
  font size; shell access remains disabled unless explicitly enabled.
- Home Assistant App/Add-on package `0.1.205` adds the Terminal plugin and
  opt-in access settings.
- ATLAS framework and Home Assistant package now identify as `0.2.0-alpha.73`.
- Home Assistant App/Add-on package `0.1.204` keeps the Expert Card Editor
  palette hidden-toggle visually hidden while a card is marked as favorite.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.93` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.203` disables and hides the Expert
  Card Editor palette hidden-checkbox whenever a card is selected as a favorite,
  including immediate draft changes.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.92` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.202` hides the Expert Card Editor
  palette hidden-checkbox immediately when a card is marked as favorite.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.91` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.201` makes the Expert Card Editor title
  controls two-column so longer German labels fit without squeezing.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.90` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.200` fixes the Card Editor palette
  scroll layout so card entries keep their natural height instead of being
  squeezed into the visible list area.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.89` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.199` widens the Card Editor palette
  sidebar again and restores a two-column palette card layout so mapped HACS
  cards no longer overlap or appear squeezed.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.88` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.198` removes the extra Card Editor
  palette groupbox so the card list can use the sidebar height without the
  wrapping panel constraining entries.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.87` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.197` gives the Expert Card Editor card
  palette more vertical room and prevents mapped card entries from overlapping
  in the narrow sidebar.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.86` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.196` makes the Expert Card Editor
  palette panel taller and slightly wider so card entries have more room.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.85` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.195` adds groupbox-style panels around
  the Expert Card Editor controls and card palette.
- The Expert Card Editor card palette action buttons now fill the palette width
  consistently.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.84` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.194` puts the Card Editor entity
  domain shortcut grid into its own groupbox-style panel with visually
  consistent shortcut columns and button heights.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.83` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.193` moves the Expert Card Editor
  selected-card information, controls and generated HA card code above the
  editor grid in three equal columns, moves X/Y/Zoom into the controls column
  and keeps the code preview scrollable.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.82` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.192` shows entity domain shortcuts as
  a compact clickable grid with `All` first and all other domains sorted
  alphabetically.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.81` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.191` aligns the Expert Card Editor
  output layout with a compact selected-card information column, centered
  controls and a right-side code preview.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.80` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.190` compacts the selected-card detail
  panel so style and contained-card details use smaller scroll areas.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.79` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.189` hides the `Hidden` toggle
  entirely while a palette card is selected as a favorite and normalizes stored
  palette visibility states.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.78` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.188` localizes unsupported card import
  status messages for the German UI.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.77` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.187` accepts exported ATLAS card
  payloads again when importing HA card YAML.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.76` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.186` synchronizes Home Assistant
  entities from the local cached catalog to reduce repeated Home Assistant reads
  during editor startup.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.75` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.185` lazy-renders large entity lists so
  the Card Editor becomes interactive faster with large Home Assistant
  installations.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.74` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.184` preserves raw imported card
  styles in the Expert preview and exported YAML.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.73` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.183` keeps imported root `styles`
  attached to Expert editor fields while rebuilding Tabbed Card V2 and stack
  cards, so the HA card code preview and export keep those styles.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.72` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.182` preserves root `styles` during
  Card Editor import and YAML export for normalized Home Assistant cards such
  as Bubble, Entity and stack cards.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.71` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.181` preserves Tabbed Card V2 root
  `styles` during Card Editor import and Expert YAML export.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.70` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.180` adds a regression check for
  Tabbed Card V2 exports with nested `vertical-stack-in-card` and Mushroom
  children so browser bundles can be verified against the corrected YAML level
  handling.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.69` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.179` fixes Expert Card Editor YAML
  export indentation for nested custom card lists and writes imported
  template/style blocks as YAML block scalars.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.68` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.178` rebuilds the Card Editor Expert
  export from the current editor plan after importing YAML and preserves
  imported raw custom cards inside Tabbed Card V2 and stack entries.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.67` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.177` lets repository-installed plugins
  override bundled plugins with the same ID when the repository version is
  newer.
- Home Assistant App/Add-on package `0.1.176` keeps the Automation Exporter /
  Editor from splitting one automation into multiple rows at root-level trigger
  or action fragments.
- ATLAS Automation Exporter / Editor now identifies as `0.1.23` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.175` keeps Automation Exporter /
  Editor duplicate ID and alias items as red conflicts only, while the hints
  filter still includes conflict rows.
- ATLAS Automation Exporter / Editor now identifies as `0.1.22` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.174` adds Automation Exporter /
  Editor grouping and filtering by domain, area and device.
- ATLAS Automation Exporter / Editor now identifies as `0.1.21` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.173` marks Automation Exporter /
  Editor ID and alias conflicts directly in the automation list.
- ATLAS Automation Exporter / Editor now identifies as `0.1.20` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.172` removes completed Automation
  Exporter / Editor roadmap entries and leaves conflict pre-marking as the next
  visible step.
- ATLAS Automation Exporter / Editor now identifies as `0.1.19` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.171` lets File Studio open deep linked
  files directly even when the file is deeper than the initially loaded tree.
- ATLAS File Studio now identifies as `0.1.39` for repository update detection.
- Home Assistant App/Add-on package `0.1.170` applies Automation Exporter /
  Editor time-trigger quoting at the final file-write step, including list item
  lines such as `- at: 07:00:00`.
- ATLAS Automation Exporter / Editor now identifies as `0.1.18` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.169` keeps Automation Exporter /
  Editor time triggers as quoted `HH:MM:SS` strings and repairs numeric
  second-based `at:` values during export.
- ATLAS Automation Exporter / Editor now identifies as `0.1.17` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.168` removes Automation Exporter /
  Editor write-back controls, creates a timestamped safety backup when reading
  `/config/automations.yaml`, and exports both an `export-version` with `id`
  and a `bereinigte-import-version` without `id`.
- ATLAS Automation Exporter / Editor now identifies as `0.1.16` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.167` hides the red `Hidden` checkbox
  while a Card Editor palette entry is selected as a favorite, avoiding
  conflicting palette states.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.66` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.166` adds an opt-in automatic
  custom-card type mapping switch with a red safety warning under the Card
  Editor import tools.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.65` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.165` lets users hide unwanted scanned
  or mapped Expert palette cards with a red checkbox, keeps them available in
  the full list for recovery, and keeps the Card Editor loading notice visible
  long enough for slower browser starts.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.64` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.164` lets the Card Editor map
  registered but unknown Lovelace resources to local `custom:*` card types and
  use them as draggable Expert palette cards.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.63` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.163` starts the Card Editor directly
  in Expert mode and removes the visible Simple mode switch and entity-section
  heading while keeping import tools available.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.62` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.162` keeps empty nested Expert Card
  Editor stacks in exported YAML and preserves stack layout when cards are
  moved out of containers.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.61` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.161` routes new cards into the
  selected nested Expert Card Editor stack and exports stack layout hints as
  Home Assistant `grid_options`.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.60` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.160` lets nested Expert Card Editor
  stack preview cards act as drop targets and gives inserted stack entries their
  own numbered stack titles.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.59` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.159` keeps direct children of
  horizontal Expert Card Editor stack previews in fixed side-by-side columns.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.58` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.158` keeps newly inserted Expert Card
  Editor stack containers empty instead of filling them from the previous stack
  entity selection.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.57` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.157` fixes inserting additional
  horizontal and vertical stacks into Expert Card Editor containers and keeps
  those nested stacks in the exported YAML.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.56` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.156` adds a temporary Card Editor
  loading notice and lets the Expert Card Editor surface grow to fit large
  imported auto-height container cards.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.55` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.155` renders imported stack containers
  as pure containers without synthetic entity placeholders and keeps nested
  horizontal preview columns aligned to the top.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.54` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.154` preserves
  `grid_options.columns: full` during Home Assistant card import normalization,
  so Tabbed Card V2 fills the Expert Card Editor surface width.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.53` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.153` applies imported
  `grid_options.columns: full` and `grid_options.rows: auto` to Tabbed Card V2
  and root stack fields in the Expert Card Editor surface.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.52` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.152` shows nested imported stack
  containers and cards inside the Expert Card Editor surface.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.51` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.151` accepts hand-written Tabbed Card
  V2 YAML with nested stack cards and opens the imported structure in Expert
  mode.
- ATLAS Home Assistant Card Editor now identifies as `0.2.0-alpha.50` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.147` keeps Automation Exporter /
  Editor selections empty after loading or uploading automation YAML.
- ATLAS Automation Exporter / Editor now identifies as `0.1.15` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.146` makes Automation Exporter /
  Editor folder exports more robust with a File Studio create-and-write fallback
  when direct upload does not create the YAML file.
- ATLAS Automation Exporter / Editor now identifies as `0.1.14` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.145` stores Automation Exporter /
  Editor exports in timestamped run folders while keeping the YAML filenames
  clean.
- ATLAS Automation Exporter / Editor now identifies as `0.1.13` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.144` makes the Automation Exporter /
  Editor top area calmer by placing compact Status, Source and Export folder
  columns above a single tools action stack.
- ATLAS Automation Exporter / Editor now identifies as `0.1.12` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.143` adds Automation Exporter /
  Editor write-back into `/config/automations.yaml` with timestamped backups
  and ID/alias based merging.
- ATLAS Automation Exporter / Editor now identifies as `0.1.11` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.142` extends Automation Exporter /
  Editor exports with direct File Studio file links, YAML copy actions,
  conflict preview and grouped domain/area/device metadata.
- File Studio can open an initial file or folder from a `path` URL parameter.
- ATLAS File Studio now identifies as `0.1.38` and the Automation Exporter /
  Editor as `0.1.10` for repository update detection.
- Home Assistant App/Add-on package `0.1.141` now labels the Administration
  update panel as external plugin repository updates, separate from installed
  bundled plugins.
- Home Assistant App/Add-on package `0.1.140` now uses proper German umlauts
  in current Atlas, plugin and package UI text.
- Repository working guidelines now require proper German characters in
  German user-facing text while keeping technical IDs and paths ASCII where
  required.
- ATLAS File Studio now identifies as `0.1.37`, the Home Assistant Card Editor
  as `0.2.0-alpha.48`, and the Automation Exporter / Editor as `0.1.9` for
  repository update detection.
- Home Assistant App/Add-on package `0.1.139` now lets the Automation Exporter
  write selected automations into the chosen File Studio `/config` export
  folder and falls back to browser downloads if writing is unavailable.
- ATLAS Automation Exporter / Editor now identifies as `0.1.8` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.138` now links Administration to the
  public ATLAS verified plugin list in the open-source documentation.
- Home Assistant App/Add-on package `0.1.137` now lets the Automation Exporter
  load the real `/config/automations.yaml` and adds Card-Editor-style theme and
  language controls to File Studio and Automation Exporter.
- ATLAS Automation Exporter / Editor now identifies as `0.1.7` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.136` now passes the Administration
  language to the Hub, Card Editor and local plugins, keeps plugin language
  changes temporary, and lists the Automation Exporter / Editor in
  Administration.
- Home Assistant App/Add-on package `0.1.135` now rewrites Plugin Hub icons and
  launch URLs onto the active ATLAS/Ingress base path so File Studio and
  Automation Exporter no longer open stale 404 routes.
- Home Assistant App/Add-on package `0.1.134` now keeps Administration to
  Plugin Hub navigation on the active Home Assistant Ingress base path so the
  Admin Hub button no longer opens a 404 route.
- Home Assistant App/Add-on package `0.1.133` now serves extensionless browser
  module re-exports with a `.js` fallback and ships Admin/Card Editor browser
  bundles so Admin plugin cards render again.
- Home Assistant App/Add-on package `0.1.132` now fixes Admin and Card Editor
  import-map module resolution by using browser-valid relative module paths.
- Home Assistant App/Add-on package `0.1.131` now fixes Ingress loading for
  Administration/Card Editor module imports and normalizes the Hub launch path
  for the Card Editor.
- Home Assistant App/Add-on package `0.1.130` now includes the Automation
  Exporter / Editor Plugin Hub header button and the Expert Card Editor
  three-column lower work area.
- ATLAS Automation Exporter / Editor now identifies as `0.1.6` for repository
  update detection.
- Home Assistant App/Add-on package `0.1.96` now includes the File Studio
  SVG trash icon, right-aligned trash button and empty/full trash color states.
- ATLAS File Studio now identifies as `0.1.34` for repository update detection.
- Home Assistant App/Add-on package `0.1.95` now includes File Studio YAML
  hint expansion, trash restore, favorites and refined file-type icons.
- ATLAS File Studio now identifies as `0.1.33` for repository update detection.
- Home Assistant App/Add-on package `0.1.94` now includes File Studio in-app
  dialogs, multi-select actions, drag-and-drop uploads, search filters and
  backup comparison.
- ATLAS File Studio now identifies as `0.1.32` for repository update detection.
- Home Assistant App/Add-on package `0.1.93` now includes the File Studio
  Dateibaum header layout fix with the `/config` label above the icon toolbar.
- ATLAS File Studio now identifies as `0.1.31` for repository update detection.
- Home Assistant App/Add-on package `0.1.92` now includes File Studio
  history restore, GitHub issue preparation for secret-free problem reports
  and expanded Home Assistant YAML structure hints.
- ATLAS File Studio now identifies as `0.1.30` for repository update detection.
- Home Assistant App/Add-on package `0.1.91` now includes File Studio
  diagnostics, HA-oriented YAML/reload hints, save backups, history listing,
  richer search previews and conflict-aware upload/download naming.
- ATLAS File Studio now identifies as `0.1.29` for repository update detection.
- Home Assistant App/Add-on package `0.1.90` now includes the File Studio
  32x32 icon button sizing update.
- ATLAS File Studio now identifies as `0.1.28` for repository update detection.
- Home Assistant App/Add-on package `0.1.89` now includes the File Studio
  toolbar cleanup with left-aligned icon buttons, right-aligned text buttons,
  Word-wrap/Replace icons and Undo/Redo controls.
- ATLAS File Studio now identifies as `0.1.27` for repository update detection.
- Home Assistant App/Add-on package `0.1.88` now includes automatic
  read-only plugin update checks in Atlas Administration after app start or
  reload.
- Home Assistant App/Add-on package `0.1.87` now includes the File Studio
  toolbar order update with adjacent Color-icon font zoom buttons followed by
  the text-based word-wrap button.
- ATLAS File Studio now identifies as `0.1.26` for repository update detection.
- Home Assistant App/Add-on package `0.1.86` now includes File Studio
  icon-button file actions for rename, delete, copy, move, search, archive
  extraction and hidden-file display.
- ATLAS File Studio now identifies as `0.1.25` for repository update detection.
- Home Assistant App/Add-on package `0.1.85` now publishes the prepared
  `atlas/` Add-on folder at the repository root for Home Assistant update
  detection.
- File Studio now uses local PNG asset icons for save, save-as, download,
  word-wrap and image zoom controls.
- ATLAS File Studio now identifies as `0.1.24` for repository update detection.
- Home Assistant App/Add-on package `0.1.84` now includes the File Studio
  icon-button update so Home Assistant can detect the release.
- Home Assistant App/Add-on package `0.1.83` now removes the extra
  installation/local-test/sidebar README blocks and keeps German connection
  options above the matching English reference text.
- Home Assistant App/Add-on package `0.1.82` now uses a German
  installation-focused README and points local smoke tests to the ATLAS source
  repository.
- Home Assistant App/Add-on package `0.1.81` now marks the Home Assistant token
  option as a masked password field in the native Add-on configuration UI.
- File Studio editor font-size controls now apply A-/A+ changes immediately
  instead of reloading the previous saved preference before saving the new size.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.38`, the Home Assistant app package as `0.1.80`, and ATLAS File
  Studio as `0.1.22`.
- File Studio image previews now include zoom out, 100% and zoom in controls,
  and ZIP files open a simple archive-content modal without extraction.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.37`, the Home Assistant app package as `0.1.79`, and ATLAS File
  Studio as `0.1.21`.
- File Studio image preview modals now auto-size to the opened image, keep
  small images at natural size and only shrink oversized images proportionally.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.36`, the Home Assistant app package as `0.1.78`, and ATLAS File
  Studio as `0.1.20`.
- File Studio image previews now start at `70vw` by `70vh`, resize between
  `40vw`/`40vh` and `80vw`/`80vh`, and fit SVGs into the full preview stage.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.35`, the Home Assistant app package as `0.1.77`, and ATLAS File
  Studio as `0.1.19`.
- File Studio image preview modals are now resizable, remember their size and
  reuse the Card Editor diagonal resize handle style.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.34`, the Home Assistant app package as `0.1.76`, and ATLAS File
  Studio as `0.1.18`.
- File Studio image previews now open in a centered modal overlay instead of
  occupying space below the editor field.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.33`, the Home Assistant app package as `0.1.75`, and ATLAS File
  Studio as `0.1.17`.
- File Studio now previews PNG, JPG/JPEG, SVG, GIF, WebP, BMP and ICO files with
  contained scaling and a scoped asset route.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.32`, the Home Assistant app package as `0.1.74`, and ATLAS File
  Studio as `0.1.16`.
- File Studio `/addons` access is now governed by an explicit approval flag:
  Home Assistant App/Add-on installs read it from the Add-on configuration and
  show it read-only in Administration, while standalone/Docker mode can manage
  it in Administration.
- The File Studio API now exposes enabled root scopes and only shows `/addons`
  next to `/config` when the effective approval is active.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.31`, the Home Assistant app package as `0.1.73`, and ATLAS File
  Studio as `0.1.15`.
- Editor and Administration placeholders now use a dedicated brighter
  placeholder color in dark mode so hint text remains readable.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.17`, and the Home Assistant app package as `0.1.54`.
- Card Editor Home Assistant connection details are now collapsible, stay
  collapsed while connected, open automatically for missing tokens,
  disconnected or failed states, and show App/Add-on specific configuration
  guidance where relevant.
- Card Editor Administration and Plugin Hub navigation now use always-visible
  buttons outside the connection details block.
- Home Assistant Add-on README now describes the GitHub repository install path
  first and keeps local package preparation under development notes.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.15`, and the Home Assistant app package as `0.1.52`.
- Atlas Administration now loads external plugin repositories and plugin
  packages without custom request headers so GitHub Raw works in browser CORS
  mode.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.14`, and the Home Assistant app package as `0.1.51`.
- Atlas Administration now normalizes saved GitHub plugin repository URLs during
  refresh, so existing `github.com/...` entries are reloaded through their
  `raw.githubusercontent.com/.../repository.json` document.
- Repository remove buttons now use a trash icon instead of a plain `x`.
- The Card Editor now shows a direct Plugin Hub link below the Atlas
  Administration link.
- German Admin, Card Editor and Plugin Hub UI strings now use proper umlauts in
  visible labels, hints and status messages.
- Atlas plugin repositories now require an explicit ATLAS marker
  (`atlas.type: plugin-repository`) and repository plugins require
  `atlas.type: plugin`, so Home Assistant add-on repositories and unrelated
  JSON feeds are not accepted as plugin sources.
- Atlas Administration now rejects Home Assistant add-on repositories in the
  ATLAS plugin repository dialog and only stores sources that resolve to
  `kind: atlas.plugin.repository`.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.10`, and the Home Assistant app package as `0.1.47`.
- Card Editor dark mode now uses the brighter link accent for transparent
  action buttons and connected/translation status lines in the Home Assistant
  add-on.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.9`, and the Home Assistant app package as `0.1.46`.
- Card Editor dark mode now keeps the header subtitle, Card export language
  labels and translation controls readable in the GitHub-installed Home
  Assistant add-on.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.8`, and the Home Assistant app package as `0.1.45`.
- Plugin metadata can now carry localized `nameI18n` and `descriptionI18n`
  values, and Administration plus Plugin Hub render the active UI language with
  English/string fallbacks.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.7`, and the Home Assistant app package as `0.1.43`.
- Plugin Hub no longer shows the direct Card Editor header link, and the Card
  Editor dark mode now keeps Expert/editor panels on the shared dark
  Administration palette.
- Card Editor and Plugin Hub language/theme toggles now keep explicit dark-mode
  contrast for selected and unselected states.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.6`, and the Home Assistant app package as `0.1.42`.
- Atlas Editor and Plugin Hub now share the darker Administration theme palette
  for dark mode backgrounds, panels, borders and accent contrast.
- Atlas Framework packages now identify the current local preview as
  `0.2.0-alpha.5`, and the Home Assistant app package as `0.1.41`.
- Atlas Administration no longer shows the Home Assistant handoff action on
  custom repository rows.
- Atlas Administration now keeps repository plugin update checks cache-aware,
  shows available and installed plugin versions separately and removes the
  Home Assistant handoff action from ATLAS plugin cards.
- Atlas demo navigation links now preserve the selected light, dark or auto
  theme across Administration, Card Editor and Plugin Hub test pages.
- Dark theme text contrast is brighter across Administration, Card Editor and
  Plugin Hub surfaces.
- Roadmap and plugin specification now track ATLAS internationalization:
  persisted default language settings, required English fallback and planned
  French UI/documentation expansion.
- Atlas Administration now has a real light/dark/auto theme switch backed by
  persisted ATLAS theme state, and the Plugin Hub follows that preference.
- Roadmap and plugin specification now track ATLAS File Studio as the second
  reference plugin: an ATLAS-styled Home Assistant file editor with controlled
  `/config` and approved extended-path access.
- Atlas Administration now opens a HACS-inspired, Atlas-branded add-repository
  dialog with URL/type entry, repository preview and orange Atlas accent actions.
- Atlas Administration now manages custom plugin repositories in a
  HACS-inspired list with repository type selection, refresh/remove controls
  and a combined installable-plugin preview.
- The roadmap now tracks a dedicated dark ATLAS design so future UI theme
  toggles visibly affect Administration, Hub and plugin surfaces.
- Home Assistant now provides reusable panel groups, common entity
  presentations and validated light-brightness commands.
- Home Assistant service calls now report completion or failure, and the demo
  retains only non-secret configuration while retrying unexpected disconnects.
- Home Assistant now provides validated, subscription-gated light and switch
  commands; the demo requires an explicit confirmation before sending one.
- Home Assistant entity events now retain display names, raw values and units;
  the local demo can observe a comma-separated multi-entity list.
- Home Assistant status panels now support selected live entities and recognize
  available non-binary sensor values alongside binary device states.
- Home Assistant now exposes subscribable runtime lifecycle updates, and the
  browser demo provides explicit temporary-token connect and disconnect controls.
- Home Assistant now confirms event subscriptions, reports subscription
  failures and preserves remote WebSocket close reasons for runtime diagnostics.
- The local status demo now validates a Home Assistant URL and displays the
  derived WebSocket endpoint without accepting or storing credentials.
- Home Assistant now provides a browser WebSocket adapter and runtime connection
  controller with non-persistent connect and reconnect credentials.
- Home Assistant now models its WebSocket authentication, state-event protocol
  and lifecycle through an injected, network-free transport client.
- Home Assistant now provides an in-memory entity transport, automatic panel
  bindings and WebSocket URL derivation for a future authenticated connection.
- Home Assistant status panels now map local entity states, support panel
  registries and validate future connection configuration without connecting.
- Home Assistant now exposes a first themed ATLAS status panel that mounts
  through the active Renderer surface path without websocket or entity coupling.
- A local browser demo now shows the active Renderer and Theme status surface
  with visible pending, ready and blocked updates.
- Theme can now mount and style ATLAS status output through the active Renderer
  DOM-surface route, including safe status replacement on later updates.
- The active Theme package now exposes ATLAS design tokens, CSS variable and
  stylesheet generation, plus browser-compatible token application.
- Renderer target routing can now mount directly into registered DOM surfaces
  while preserving standard mount reports.
- Renderer now mounts output into concrete DOM-compatible surface elements for
  product-facing output-to-target scenarios.
- Renderer target mount integration status histories now retain dashboard status
  entries with persistent appends, snapshots, exports and state filters.
- Renderer target mount integration readiness catalogs now provide snapshots,
  exports, focused handoff filters and a compact dashboard status summary.
* Renderer target mount integration readiness now provides compact snapshots
  and data-only handoffs for later integration transfer.
* Renderer target mount integration readiness now reviews diagnostic catalog
  exports into ready or blocked gates with stable issue reporting.
* Renderer target mount batch diagnostic catalogs now provide compact snapshots
  and export envelopes with ready/exportable state.
* Renderer target mount batch diagnostic catalogs now collect handoffs and
  summarize ready, blocked and transferable counts for integration layers.
* Renderer target mount batch diagnostics now provide compact snapshots and
  data-only handoffs for transferring ready batch decisions.
* Renderer target mount batch diagnostics now close routed batch executions into
  ready or blocked decisions with failure and issue counts.
* Renderer target mount batch reports can now be consumed with existing report
  filters, and failed batch executions can be selected by reference for
  diagnostics.
* Renderer unified target mount batches now execute ordered Memory/DOM requests,
  preserve per-entry registry overrides and summarize reported lifecycle
  records.
* Renderer unified target mounts can now emit result, lifecycle, diagnostic and
  report data from the same Memory/DOM adapter routing path.
* Renderer mount adapter routing now provides a default Memory/DOM registry,
  target-kind adapter resolution and unified execution with missing-adapter and
  invalid-surface failure results.
* Renderer DOM mounting now provides a controlled surface-target usage path that
  records output HTML by target identifier while rejecting memory targets and
  missing identifiers without browser, Theme or Home Assistant bindings.
* Renderer memory mounting now provides the first concrete renderer usage path
  by mounting output content into memory targets while rejecting non-memory
  targets without DOM, Theme or Home Assistant bindings.
* Renderer memory mounting now supports record lookup, store summaries,
  adapter-based memory mount plans and execution through the shared mount-plan
  executor.
* Renderer memory mounting now supports in-place store clearing, latest-record
  lookup, mount result diagnostics and full output-to-record scenario coverage.
* Added a G2.5 stabilization review that records the 100% sprint close-out,
  quality gates, current stability posture and recommended next product phase.
* Framework readiness now has a dedicated `@atlas/workspace` package that
  verifies active package inventory, root manifests, dependency rules, quality
  gates and planned integration closures.
* Framework capability direction now selects Renderer output-to-target mounting
  as the next concrete capability while keeping Theme, Home Assistant and
  Devtools public APIs closed.
* Renderer mount planning now describes output-to-target mount plans,
  readiness gates and plan reports without executing adapters or binding to
  concrete platforms.
* Renderer mount plan execution now routes ready plans through generic guarded
  adapter and platform-adapter resolutions while preserving manual non-execution
  and integration-free result boundaries.
* Renderer mount lifecycle records now describe planned, executed and reported
  mount work across plans, results and diagnostics without adding concrete DOM,
  Theme or Home Assistant bindings.
* Renderer mount reporting now aggregates lifecycle records into compact report
  and summary shapes with plan strategy, quality gates, mounted state and
  diagnostics issues while staying free of DOM, Theme and Home Assistant
  bindings.
* Renderer mount report consumption now filters lifecycle-backed reports by
  state, mounted status and diagnostics status while returning matching summary
  counts without adding integration metadata.
* Renderer mount report consumers now provide a generic sync or async consumer
  integration point for consumption views while preserving summary references
  and integration-free boundaries.
* Renderer mount report consumer registries now add generic lookup and
  first-candidate selection while preserving consumer references and avoiding
  handler execution during selection.
* Renderer mount report consumer registry conflicts now detect duplicate
  consumer names and resolve them with the existing first-candidate policy
  without invoking consumer handlers.
* Renderer mount report consumer diagnostics now inspect consumer results into
  stable success, not-consumed and failure diagnostics without platform
  metadata.
* Renderer mount report consumer diagnostic aggregation now combines multiple
  consumer diagnostic reports into stable ordered aggregate diagnostics without
  platform metadata.
* Renderer mount report consumer diagnostic aggregation summaries now expose
  compact consumer, failure and issue counts derived from aggregate
  diagnostics.
* Renderer mount report consumer diagnostic policy evaluation now provides
  stable summary-derived gate results for failed consumers and exceeded issue
  limits.
* Renderer mount report consumer diagnostic execution now runs consumers and
  returns stable result-plus-diagnostic output, including rejected handler
  failures.
* Renderer mount report consumer diagnostic batch execution now runs ordered
  consumer sets into executions, aggregate diagnostics, summaries and optional
  policy evaluations.
* Renderer mount report consumer diagnostic registry execution now delegates
  ordered registry consumers through batch diagnostics without changing lookup
  or conflict behavior.
* Renderer mount report consumer diagnostic registry execution closure now
  reviews registry executions with counts, conflict state, diagnostics state
  and optional policy state.
* Renderer mount report consumer diagnostic delivery now packages registry
  execution closures into ready-state delivery envelopes without transport or
  platform metadata.
* Renderer mount report consumer diagnostic delivery manifests now group
  delivery envelopes with ready, blocked and issue counts while staying
  transport-neutral.
* Renderer mount report consumer diagnostic delivery manifest closure now
  reviews manifests with delivery, ready, blocked and collected issue counts.
* Renderer mount report consumer diagnostic delivery bundles now package
  manifest closures into data-only bundle state with ready, manifest and issue
  counts.
* Renderer mount report consumer diagnostic delivery bundle snapshots now
  expose compact bundle summaries without closure payloads or integration
  metadata.
* Renderer mount report consumer diagnostic delivery snapshot catalogs now
  group bundle snapshots with ready, blocked and issue counts.
* Renderer mount report consumer diagnostic delivery exports now package
  snapshot catalogs into stable ready-state export envelopes.
* Renderer integration preparation now wraps diagnostic delivery exports in
  explicit data-only preparation state with concrete integration boundaries
  disabled.
* Renderer integration readiness now reviews preparation state into stable
  readiness results with blocked boundary names and preparation issues.
* Renderer integration handoffs now wrap readiness reviews in data-only handoff
  envelopes with ready state, issue counts and readiness references.
* Renderer integration handoff snapshots now expose compact handoff summaries
  with preparation names while omitting readiness payloads.
* Renderer integration handoff snapshot catalogs now group compact handoff
  summaries with copied snapshot lists and ready, blocked and issue counts.
* Renderer concrete integration boundary reviews now evaluate handoff snapshot
  catalogs while keeping transport, DOM, Home Assistant, Theme and platform
  boundaries closed.
* Renderer concrete integration boundary decisions now derive data-only
  first-open candidates from boundary reviews.
* Renderer concrete integration boundary plans now wrap decisions in data-only
  preparation steps without execution hooks.
* Renderer concrete integration boundary plan snapshots now expose compact plan
  summaries without decision payloads.
* Renderer concrete integration boundary plan snapshot catalogs now group
  compact plan summaries with copied snapshot lists and ready, blocked and issue
  counts.
* Renderer concrete integration boundary execution preparations now derive
  non-executable preparation state from boundary plan snapshot catalogs.
* Renderer concrete integration boundary execution closures now summarize
  execution preparations into closed, non-executable result state.
* Renderer concrete integration boundary execution closure snapshots now expose
  compact non-executable closure summaries without preparation payloads.
* Renderer concrete integration boundary execution closure snapshot catalogs now
  group compact closure summaries while keeping executable counts fixed at zero.
* Renderer concrete integration boundary execution deliveries now wrap closure
  snapshot catalogs in non-executable ready-state delivery envelopes.
* Renderer concrete integration boundary execution delivery snapshots now expose
  compact non-executable delivery summaries without catalog payloads.
* Renderer concrete integration boundary execution delivery snapshot catalogs
  now group compact delivery summaries while keeping executable counts fixed at
  zero.
* Renderer concrete integration boundary execution exports now wrap delivery
  snapshot catalogs in non-executable export envelopes.
* Renderer concrete integration boundary execution export snapshots now expose
  compact non-executable export summaries without catalog payloads.
* Renderer concrete integration boundary execution export snapshot catalogs now
  group compact export summaries while keeping executable counts fixed at zero.
* Renderer concrete integration boundary finalizations now wrap execution export
  snapshot catalogs as finalized, non-executable boundary state.
* Renderer concrete integration boundary finalization snapshots now expose
  compact finalized, non-executable summaries without catalog payloads.
* Renderer concrete integration boundary finalization snapshot catalogs now
  group compact finalization summaries while keeping executable counts fixed at
  zero.
* Renderer concrete integration boundary finalization handoffs now wrap
  finalization snapshot catalogs in finalized, non-executable handoff envelopes.
* Renderer concrete integration boundary finalization handoff snapshots now
  expose compact finalized, non-executable handoff summaries without catalog
  payloads.
* Renderer concrete integration boundary finalization handoff snapshot catalogs
  now group compact handoff summaries while keeping executable counts fixed at
  zero.
* Renderer concrete integration boundary finalization exports now wrap handoff
  snapshot catalogs in finalized, non-executable export envelopes.
* Renderer concrete integration boundary finalization export snapshots now
  expose compact finalized, non-executable export summaries without catalog
  payloads.
* Renderer concrete integration boundary finalization export snapshot catalogs
  now group compact export summaries while keeping executable counts fixed at
  zero.
* Renderer concrete integration boundary releases now wrap finalization export
  snapshot catalogs in released, non-executable release envelopes.
* Renderer concrete integration boundary release snapshots now expose compact
  released, non-executable release summaries without catalog payloads.
* Renderer concrete integration boundary release snapshot catalogs now group
  compact release summaries while keeping executable counts fixed at zero.
* Renderer concrete integration boundary release exports now wrap release
  snapshot catalogs in exported, non-executable envelopes.
* Renderer concrete integration boundary release export snapshots now expose
  compact exported, non-executable export summaries without catalog payloads.
* Renderer concrete integration boundary release export snapshot catalogs now
  group compact export summaries while keeping executable counts fixed at zero.
* Renderer concrete integration boundary release closures now wrap release
  export snapshot catalogs in closed, non-executable closure envelopes.
* Renderer concrete integration boundary release closure snapshots now expose
  compact closed, non-executable closure summaries without catalog payloads.
* Renderer concrete integration boundary release closure snapshot catalogs now
  group compact closure summaries while keeping executable counts fixed at zero.
* Renderer concrete integration boundary release closure exports now wrap
  closure snapshot catalogs in exported, non-executable envelopes.
* Renderer concrete integration boundary release closure export snapshots now
  expose compact exported, non-executable export summaries without catalog
  payloads.
* Renderer concrete integration boundary release closure export snapshot
  catalogs now group compact export summaries while keeping executable counts
  fixed at zero.
* Renderer concrete integration boundary release closure deliveries now wrap
  closure export snapshot catalogs in delivered, non-executable envelopes.
* Theme and Devtools integration reviews now protect package-root closure,
  required-layer ordering, activation gate copies, dependency boundary ordering
  and pre-activation dependency independence.
* Home Assistant integration review now protects package-root closure,
  required-layer ordering, activation gate copies, dependency boundary ordering
  and pre-activation dependency independence.
* Renderer platform adapter integration review now protects Home Assistant-style
  metadata as Renderer-only data across adapters, registry, lookup, selection,
  conflict resolution, mounting and diagnostics.
* Renderer platform adapter diagnostic review now protects mount failure codes,
  Error and string failure reports, unresolved success reports, metadata
  boundaries and report independence.
* Renderer platform adapter selection review now protects request references,
  empty platform states, selected and missing result shape, and no-mount
  first-candidate behavior.
* Renderer platform adapter conflict review now protects conflict references,
  duplicate grouping, resolution shape and guarded mount failure boundaries.
* Renderer platform adapter registry and lookup review now protects platform
  adapter references, registry ordering, lookup misses and first-match behavior.
* Renderer adapter selection and platform adapter review now protects selection
  candidate references, no-mount selection and platform adapter metadata boundaries.
* Renderer adapter conflict review now protects conflict references, duplicate
  grouping, resolution shape and guarded mount failure boundaries.
* Renderer adapter review now protects adapter shape, mount handler references,
  registry ordering and lookup result reference behavior.
* Renderer output, target and mount contract review now protects descriptive
  data boundaries, reference preservation and failure-message behavior.
* Renderer pipeline review now protects host context pass-through, stage result
  ordering, mixed completion and rejection boundaries before output work.
* Core public API review now protects the compact Core package-root value
  surface before returning to Renderer boundary work.
* Renderer host context review now protects Core Runtime host pass-through,
  diagnostics visibility and pipeline context ownership.
* Core Runtime host review now protects configuration, custom events/services,
  module registration, validation and diagnostics pass-through behavior.
* Core lifecycle review now protects Runtime lifecycle pass-through results,
  idempotency, events and error propagation through Core.
* Core Runtime event review now protects pass-through lifecycle, module,
  diagnostic and subscription disposal behavior above Runtime.
* Runtime lifecycle event review now protects lifecycle payloads, awaited
  subscribers and duplicate terminal event suppression.
* Runtime diagnostics event review now protects diagnostic event payloads,
  duplicate suppression and awaited lifecycle ordering.
* Core diagnostics review now protects read-through Runtime diagnostic context,
  issue severity and live health inspection through Core.
* Devtools activation readiness now tracks internal activation, dependency and
  closed public API checks before concrete diagnostics tooling work.
* Theme activation readiness now tracks internal activation, dependency and
  closed public API checks before concrete theme model work.
* Home Assistant integration boundary readiness now tracks internal activation,
  dependency and closed public API checks before concrete integration work.
* Repository governance documentation.
* `ATLAS.md` project constitution.
* `ROADMAP.md` strategic development roadmap.
* `SPRINTS.md` sprint index.
* `SNAPSHOTS.md` snapshot index.
* GitHub issue templates.
* GitHub pull request template.
* Build artifact policy documentation.
* Source-boundary documentation.
* Integration package readiness specification.
* `@atlas/kernel` workspace package.
* `@atlas/renderer` workspace package activation above Core.
* Renderer pipeline boundary contracts.
* Renderer sequential pipeline execution helper.
* Renderer output boundary contracts.
* Renderer target boundary contracts.
* `DefaultEventBus` public export from `@atlas/kernel`.
* `RuntimeHost` and runtime lifecycle events from `@atlas/runtime`.
* Runtime service keys for application and EventBus composition.
* Runtime module registration and activation events.
* Kernel module dependency resolution and Runtime dependency-ordered activation.
* Optional module stop and dispose contracts with reverse-order Runtime shutdown.
* Module version compatibility validation for Runtime dependencies.
* Runtime module lifecycle diagnostics with statuses, timing and errors.
* RuntimeHost configuration contracts and startup configuration validation.
* RuntimeHost health reporting derived from module diagnostics.
* RuntimeHost diagnostic reports using Foundation diagnostics contracts.
* Runtime diagnostic change events with health transition payloads.
* Core Runtime host entry point above `@atlas/runtime`.
* Core Runtime diagnostics helper above Runtime health and diagnostic reports.
* Core Runtime lifecycle transition helper above Runtime host lifecycle methods.
* Core Runtime event subscription helper above Runtime host events.
* Core package-root API contract tests.
* Renderer package-root API contract tests.
* Runtime package-root API contract tests.

### Changed

* Repository structure cleanup.
* Documentation organization improvements.
* Package README consistency.
* Package TypeScript build output alignment.
* Roadmap foundation/runtime boundaries.
* Public package-boundary documentation.
* Kernel source promoted from reference code to a configured workspace package.
* Kernel public API validation and consumer-level test coverage.
* Runtime package promoted from placeholder to active workspace package.
* Kernel container aligned with its public `ServiceContainer` contract.
* Runtime module activation through the Kernel module contract.
* Missing and cyclic Runtime module dependencies now reject startup.
* Runtime disposal now propagates module shutdown failures without claiming disposal.
* Incompatible required and present optional module versions now reject startup.
* Runtime module activation and shutdown failures are now visible in diagnostics.
* Invalid Runtime application and module configuration now rejects before startup.
* Runtime module diagnostics now aggregate into host health state.
* Runtime health now maps to stable diagnostic issue codes.
* Runtime health transitions now publish diagnostic change events.
* Runtime module registration no longer publishes hidden asynchronous diagnostic events.
* `@atlas/core` is now an active package with a Runtime dependency.
* Planned integration package dependency direction is now documented above Core.
* `@atlas/renderer` is now an active package with a Core dependency.
* Renderer public API coverage now protects value and type exports.
* Renderer now exposes an ordered pipeline stage contract without a rendering engine.
* Renderer pipeline creation now preserves stage order independently from source arrays.
* Renderer pipeline execution now reports aggregate completion from stage results.
* Renderer pipeline execution review now covers empty and asynchronous pipelines.
* Renderer output now records kind, name and optional string content without targets.
* Renderer output review now covers optional content and current output kinds.
* Renderer target contracts now describe target kind, name and optional identifier.
* Renderer target review now covers optional identifiers and current target kinds.
* Renderer mount contracts now describe output-to-target requests and mount results.
* Renderer mount review now covers current mount result states.
* Renderer adapter contracts now describe named synchronous or asynchronous mount handlers.
* Renderer adapter review now covers adapter names and mount request delivery.
* Renderer adapter registries now capture ordered adapter lists before lookup behavior.
* Renderer adapter registry review now covers empty registry contracts.
* Renderer adapter lookup contracts now describe lookup requests and results before search behavior.
* Renderer adapter lookup review now covers stable lookup request and result shapes.
* Renderer adapter registry search now finds adapters by name and reports misses.
* Renderer adapter registry search review now covers first-match behavior.
* Renderer adapter conflict contracts now describe duplicate-name adapter groups.
* Renderer adapter conflict review now covers empty conflict adapter groups.
* Renderer adapter conflict detection now reports duplicate-name adapter groups.
* Renderer adapter conflict detection review now covers empty registries.
* Renderer adapter conflict resolution contracts now describe unresolved and resolved states.
* Renderer adapter conflict resolution review now covers embedded conflict copy behavior.
* Renderer adapter selection contracts now describe candidate selection requests and results.
* Renderer adapter selection review now covers empty candidate requests.
* Renderer adapter selection policy helper now selects the first candidate explicitly.
* Renderer adapter selection policy review now protects candidate order.
* Renderer adapter conflicts can now resolve through first-candidate selection.
* Renderer adapter conflict integration review now protects copy boundaries.
* Renderer adapter registry conflicts can now resolve through first-candidate selection.
* Renderer adapter registry resolution review now protects conflict ordering.
* Renderer resolved adapter choices can now drive guarded mount execution.
* Renderer resolved adapter mounting review now covers asynchronous adapters.
* Renderer resolved adapter mounting now reports rejected adapter mounts.
* Renderer adapter mount failure review now covers non-Error rejections.
* Renderer mount failures can now be inspected as Foundation-compatible diagnostic reports.
* Renderer mount diagnostics review now covers package-root exports and successful reports.
* Renderer platform adapter boundary contracts now describe platform adapter metadata.
* Renderer platform adapter review now covers capability copy behavior and empty capability lists.
* Renderer platform adapter registry contracts now capture ordered platform adapter lists.
* Renderer platform adapter registry review now protects package-root empty registry creation.
* Renderer platform adapter lookup contracts now describe platform lookup requests and results.
* Renderer platform adapter lookup review now protects package-root copy behavior.
* Renderer platform adapter registry search now finds platform adapters by platform.
* Renderer platform adapter registry search review now protects package-root first-match behavior.
* Renderer platform adapter conflict contracts now describe duplicate platform adapter groups.
* Renderer platform adapter conflict review now protects package-root empty conflict groups.
* Renderer platform adapter conflict detection now reports duplicate-platform adapter groups.
* Renderer platform adapter conflict detection review now protects package-root no-conflict behavior.
* Renderer platform adapter conflict resolution contracts now describe unresolved and resolved states.
* Renderer platform adapter conflict resolution review now protects package-root copy behavior.
* Renderer platform adapter selection contracts now describe candidate selection requests and results.
* Renderer platform adapter selection review now covers empty candidate requests.
* Renderer platform adapter selection policy helper now selects the first candidate explicitly.
* Renderer platform adapter selection policy review now protects candidate order.
* Renderer platform adapter conflicts can now resolve through first-candidate selection.
* Renderer platform adapter conflict integration review now protects copy boundaries.
* Renderer platform adapter registry conflicts can now resolve through first-candidate selection.
* Renderer platform adapter registry resolution review now protects conflict ordering.
* Renderer resolved platform adapter choices can now drive guarded mount execution.
* Renderer resolved platform adapter mounting review now covers asynchronous adapters.
* Renderer resolved platform adapter mounting now reports rejected adapter mounts.
* Renderer platform adapter mount failure review now covers non-Error rejections.
* Renderer platform adapter mount failures can now be inspected as diagnostic reports.
* Renderer platform adapter mount diagnostics review now covers successful reports.
* Renderer platform adapter integration boundary review now keeps concrete platform behavior outside Renderer.

### Fixed

* Removed tracked `node_modules` from Git version control.
* Removed tracked generated build artifacts from version control.
* Corrected Foundation documentation that implied a public EventBus API.

### Removed

* None.

### Security

* None.

---

## [0.2.0-alpha.1] - Initial Foundation

### Added

#### Foundation

* Foundation package architecture.
* Monorepo workspace.
* TypeScript project configuration.
* Shared build infrastructure.

#### Core

* Registry infrastructure.
* Lifecycle foundation.
* Diagnostics foundation.
* Result domain.
* Capabilities.
* Event contracts.

#### Architecture

* Layered package architecture.
* Public API strategy.
* Internal implementation boundaries.
* Package dependency rules.
* Module dependency model.
* Architecture Decision Record (ADR) process.

#### Documentation

* Architecture documentation.
* ADR collection.
* Sprint documentation.
* Release documentation.
* Project specifications.

### Changed

* Repository organization.
* Documentation structure.
* Package architecture refinement.

### Fixed

* Repository cleanup.
* Removed tracked dependency artifacts.
* Improved repository health.

### Security

* Initial security baseline established.

---

## Release Policy

ATLAS follows Semantic Versioning.

Release channels:

* Alpha
* Beta
* Release Candidate (RC)
* Stable

Every release must satisfy the defined quality gates before publication.

---

## References

* Semantic Versioning: https://semver.org/
* Keep a Changelog: https://keepachangelog.com/

---

*This document is maintained as part of the official project documentation.*
