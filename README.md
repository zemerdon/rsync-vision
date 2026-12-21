# Rsync Vision

A lightweight terminal interface for local rsync transfers on Linux. Use a dual-pane browser to select files and directories, preview proposed changes, and start persistent transfers with GNU Screen. Monitor transfer progress and disk activity without a web server.

## Installation

Download the appropriate Linux x86-64 binary and its SHA256 file from GitHub Releases. Verify the checksum in the download directory using sha256sum -c FILE.sha256, replacing FILE with the executable filename.

On Debian 12 or newer:

    sudo apt install rsync screen
    sudo install -m 0755 FILE /usr/local/bin/rsync-vision
    rsync-vision --version
    screen -S rsync-vision rsync-vision

Replace FILE with the downloaded executable. Run under the account with the necessary source and destination access. Use root only when required.

## Current candidate (1.1.0-rc1)

- Dual-pane local browser, file selection, preview before write, normal merge/copy.
- Persistent detached job queue, progress, pause, resume, cancel and retry.
- Normal, checksum and size-only comparison modes; opt-in deletion.
- F4 Disk Activity and separate rsync-vision --disk-activity mode, with optional ZFS pool metrics.

There is no remote endpoint browsing yet. Preflight totals are estimates, not a proof of data integrity. Size-only comparison can skip same-size changed contents. The candidate has passed automated Debian 12 and packaged worker tests; real ZFS pool acceptance is pending.

**Pre-release:** test with disposable data before relying on it for important backups.
