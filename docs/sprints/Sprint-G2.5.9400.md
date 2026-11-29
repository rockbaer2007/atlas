# Sprint G2.5.9400 - Real local Linux terminal prompt

2026-11-29. ATLAS App 0.1.337; frontend integration remains 0.1.307.

Replace the fixed atlas label with Bash's actual user, short hostname and
working-directory expansions. Root gets #, other users $, and home remains ~.
Apply this only to standard local Unix sessions, even when an SSH profile is
configured. Preserve Oh My Posh themes, SSH remote prompts, Windows behavior,
environment credential filtering, settings and existing files.

Source archives and the previous server file are retained under
M:/backups/atlas-terminal-prompt-20261129. A full .193 backup was created and
verified before changes: cc4b35fa, 2026-11-29 19:05 Europe/Berlin, 314.63 MB,
including HA/history, all apps, local app sources, share/media and SSL.

Local verification: build, syntax checks, Home Assistant package tests,
app/package preservation tests and frontend tests passed. Four prompt tests
cover actual Bash identity and cd updates, selected themes, SSH and Windows;
these now also run in Linux CI. The Windows Bash check uses uname -n to avoid
the incompatible native Windows hostname command.

## Live Linux qualification on .193

The user gave action-time approval to install/run the unpublished code and to
use the existing .193 Terminal credential temporarily, removing its browser
copy after the test. No credential value is recorded or published.

Initial file replacement reported success, but inspection of the actual server
source still showed the previous prompt. A guarded, two-line replacement in
the actual container retained the old source in /data. HA's native App restart
then restored the installed image's server source. No version number was
rewritten to disguise that behavior: this stage still uses App0.1.336.

Before publication, the exact new createTerminalEnvironment function was read
from the modified server source and evaluated with the actual Linux process
environment, then used by a real /bin/bash subprocess inside .193. It displayed
root@a5967f93-atlas:/#, root@a5967f93-atlas:/config# and /# again after cd.
Independent id, hostname and pwd output matched. The existing outer shell
still used its old prompt, as expected. No application settings were changed.

## Regular App update and persistent prompt

After successful GitHub Linux CI, the App repository offered 0.1.337 through
HA's normal update dialog. The optional previous-version backup was enabled
in addition to the full backup. Installation completed and HA reports both
installed/latest as 0.1.337. No App configuration was saved or changed.

The ordinary embedded Terminal then displayed root@a5967f93-atlas:/# directly.
id -un, hostname and pwd agreed with the displayed identity and directory.
cd /config changed the visible prompt to /config#; cd / restored /#.
After a further native ATLAS App restart, reconnecting again displayed the
correct root prompt. This qualifies the actual packaged runtime, not only
the earlier function/subprocess test. Font size remained 14 px and the local
target, Standard theme and DE/Auto preferences remained unchanged.

The temporary browser credential was cleared through the Terminal's own
control. After the user dismissed an unrelated Chrome extension UI, the empty
token field was verified both before and after reloading and reopening the
Terminal. No token value is included in logs, screenshots or published documentation.

The full runtime was built and installed by HA on .193. The local Windows
Docker build could not run because Docker Desktop's Linux daemon was absent.
Terminal plugin and frontend integration versions are unchanged.
