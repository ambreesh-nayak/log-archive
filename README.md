# log-archive

A Bash CLI that packs a log directory into a timestamped `.tar.gz` archive and records each run.

## Usage

```bash
chmod +x log-archive.sh
./log-archive.sh <log-directory>
```

Example:

```bash
sudo ./log-archive.sh /var/log
```

## What it does

- Writes `archives/logs_archive_YYYYMMDD_HHMMSS.tar.gz` under the current directory
- Appends a timestamped line to `archive.log` for each run
- Exits with code `1` if no directory is given and `2` if the directory does not exist
- Leaves the original logs in place

## Run it on a schedule

```cron
0 2 * * * cd /opt/log-archive && ./log-archive.sh /var/log
```

Built for the [roadmap.sh Log Archive Tool project](https://roadmap.sh/projects/log-archive-tool).
