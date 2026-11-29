# Sprint G2.5.9398 - Shared plugin chrome

2026-11-29. ATLAS App 0.1.335. User explicitly authorizes .193 for this test.

## ATLAS distribution

Shared CSS and appearance controls have canonical sources in examples/shared.
The bundled Terminal and File Studio copies use the same full-width header,
theme choices, Plugin Hub and right-aligned DE/EN/FR controls. File Studio can
hide its tree and folder list independently. Existing stored pane widths,
explicit width limits and connection settings are retained. New installations
default to unrestricted workspace width.

Standalone plugin changes are maintained in their own repositories and are not
counted here as ATLAS sprint implementation work. The ATLAS bundle includes
their updated Terminal 0.1.11 and File Studio 0.1.53 assets. The add-on mirror is
prepared in a separate checkout to preserve pre-existing local deletions in the
user's original add-on repository.

## Verification

Fresh PC source archives and a complete HA backup were created before .193
changes. The full HA backup is named "ATLAS vor einheitlicher Pluginoberfläche
2026-11-29" (301.82 MB). The installed App 0.1.334 was initially stopped and was
started for the requested test; autostart and other settings were not changed.
The existing HA sidebar points at .177, so tests use .193:4176 directly.

The four updated plugin surfaces were exercised on .193. File Studio uses the
available width and expands its editor to the entire workspace when both
navigation panes are hidden; the panes were restored after testing. All four
surfaces fit a 390 px viewport without horizontal document overflow. Viewport
override, test language choice and navigation visibility were restored.

Icon copy success messages were observed on HTTP in the two icon plugins.
The browser automation clipboard is separate from the native page clipboard;
no independent native clipboard-content assertion is claimed. Unit tests
verify the exact text passed to both copy methods and correct failure results.
No terminal session, device command or File Studio file write was needed.

The seven shared project summaries, repository list and plugin activation /
settings metadata match the pre-test snapshot. Each replaced plugin has a
verified retained recovery snapshot. The initial false project-name mismatch
was a local backup reader using the Windows default encoding; UTF-8 comparison
confirms no project-name change and no repair was applied.

Local pnpm build, node syntax check and 431 Home Assistant package tests pass.
The 43 app/preservation/package tests pass. External plugin tests and package
byte checks pass separately. Documentation is updated in DE/EN/FR.

Evidence: M:/backups/atlas-unified-ui-20261129-141649.
