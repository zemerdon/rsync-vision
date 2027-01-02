# Rsync Vision

A lightweight terminal interface for local rsync transfers on Linux. Select files and directories in a dual-pane browser, preview proposed changes, and start persistent transfers with GNU Screen. Monitor transfer progress and disk activity without a web server.

## Install or update — latest stable

On Debian 12 or newer, download the latest Linux x86-64 executable and verify the checksum before installing:

    sudo apt install rsync screen curl ca-certificates
    workdir=$(mktemp -d)
    cd "$workdir"
    curl -fL -o rsync-vision-linux-x86_64 https://github.com/zemerdon/rsync-vision/releases/latest/download/rsync-vision-linux-x86_64
    curl -fL -o rsync-vision-linux-x86_64.sha256 https://github.com/zemerdon/rsync-vision/releases/latest/download/rsync-vision-linux-x86_64.sha256
    sha256sum -c rsync-vision-linux-x86_64.sha256 && sudo install -m 0755 rsync-vision-linux-x86_64 /usr/local/bin/rsync-vision
    rsync-vision --version
    sudo screen rsync-vision

- [Latest stable release](https://github.com/zemerdon/rsync-vision/releases/latest)
- [Latest Linux x86-64 binary](https://github.com/zemerdon/rsync-vision/releases/latest/download/rsync-vision-linux-x86_64)
- [SHA256 checksum](https://github.com/zemerdon/rsync-vision/releases/latest/download/rsync-vision-linux-x86_64.sha256)
- [Third-party notices](https://github.com/zemerdon/rsync-vision/releases/latest/download/rsync-vision-THIRD-PARTY-NOTICES.txt)

Finish active jobs and close older clients before updating. Since v1.1.2, normal operation requires root: sudo rsync-vision. Help and version do not require root. Older standard-user histories are not migrated automatically. The Update button (F9) checks official GitHub stable releases and installs only after confirmation, checksum/version verification and when all other sessions and transfers are closed. Standard installation at /usr/local/bin/rsync-vision required; exit and relaunch after installation. Upgrade to 1.1.2 manually once using the commands above.

## Features

- Dual-pane local browser, file selection, mandatory read-only preview before write, normal merge/copy.
- F1 Activity: unified preflight and transfer monitor, timestamped scrollable file reports, expandable folder totals, overall/current-file progress bars, elapsed time, average throughput, estimated remaining time (ETA) on the Overall estimate line, estimated data remaining and seconds since the last reported forward progress. Only current jobs appear in Activity; finished jobs remain in History. F toggles files/folders, G cycles file filters, H toggles hierarchy; +/- changes ordering. View preferences persist. Copy runs a read-only preflight and requires confirmation.
- Persistent detached job queue, progress, pause, resume, cancel and retry.
- Persistent transfer completion and history summaries, native rsync statistics and paged full transfer logs; explicit failure/diagnostic details.
- Full-width teal table cursor and green picked-folder/file highlights, both with bold white text and persistent [X] markers, arrow navigation between buttons, high-contrast ASCII checkboxes, uniform single-line form outlines, teal shortcuts with white descriptions, F8 option help, root/UID indicator and permission warnings.
- Preview/approval/queue/launch mount and selected-entry identity safety checks (not atomic filesystem snapshots).
- Normal, checksum and size-only comparison modes; opt-in deletion.
- F3 text-only numeric Disk Activity and separate sudo rsync-vision --disk-activity mode, with optional ZFS pool metrics.
- F6 directory-pair profiles; F4 copy, F5 refresh, F7 history, F10 exit. Space selects in the browser; context controls appear above the permanent function-key row, separated by a blank line when terminal height permits.
- F2 Schedules: native systemd calendar and completion-relative interval timers, live read-only preflight, cancellation, shared transfer history and manual run-now. Unattended schedules require persistent local filesystem identity (ZFS GUID or block filesystem UUID); network and ephemeral mounts are refused. Calendar uses server timezone or explicit systemd timezone. Optional deletion is restricted to selected child directories; top-level destination-only entries are preserved.

Local and mounted paths only; remote endpoints are not yet supported. Preflight totals are estimates, not proof of data integrity. Size-only comparison can skip same-size changed contents. Automated Debian 12 and 13 packaged tests and isolated real systemd lifecycle passed; real ZFS pool acceptance remains pending. Test with disposable data before relying on it for important backups.

## Release policy

This public repository has one stable branch and distributes approved stable binaries only. Development source, branches and build candidates are maintained separately. Version-specific releases remain available in the Releases list; the earlier 1.1.0-rc1 pre-release is retained as historical testing material.

### GNU Screen sessions
Launch with sudo screen rsync-vision or sudo screen rsync-vision --disk-activity. From 1.2.5, an unnamed GNU Screen session owned by the current user is automatically named rsync-vision-UI or rsync-vision-DISKS; concurrent same-role sessions receive a PID suffix. Explicit Screen names are preserved; direct terminal launches do not start Screen, and older running sessions are not renamed. Naming is best effort if Screen is unavailable or socket access is refused. Use sudo screen -ls to distinguish UI/monitor sessions from rsync-vision-XFER-<source>-<job-id> workers. Multiple selections use multi-N; labels are bounded and sanitised. The full job ID prevents ambiguity. For long Screen socket directories the name falls back to rv-XFER-<short-label>-<job-id>, or rv-<job-id>; excessive socket path lengths are refused before launch. Activity shows the worker name. Ctrl+A then D detaches safely; terminating a worker can interrupt a transfer. Cancel via F1 Activity instead. Existing rv-<job-id> workers remain supported.

Activity navigation hints appear in the bottom footer, with teal keys and white descriptions. Focus the log with L before scrolling.
