# FFMpegEncoder

![PHP](https://img.shields.io/badge/PHP-5.x-777BB4?logo=php&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-CLI-007808?logo=ffmpeg&logoColor=white)
![Status](https://img.shields.io/badge/status-archived-lightgrey)

A cron-driven PHP worker (last updated 2018) that pulls videos off a database-backed processing queue and generates screen-capture thumbnails with FFmpeg, forking one child process per output format so the jobs run in parallel.

> **Archived reference code.** This is a single script from a larger media pipeline. It expects a `Database.php` helper, a `queue.ini` file, the `ffmpeg-php` extension and server-specific paths that are not in this repository.

## How it works

1. **Single-run lock.** A touch file marks a job as running. If a previous run left a lock older than 30 minutes it is cleared, so a crashed run can't block the queue forever.
2. **Dequeue.** Reads the oldest unprocessed row from `process_queue` (model, set id, type, filename) and looks up the set's location in a second database.
3. **Prepare output.** Builds the thumbnail directory tree (`thumbs/ScreenCaps/` and `bigthumbs/ScreenCaps/`) with a recursive `create_dirs()` helper.
4. **Fork per format.** Uses `pcntl_fork()` to run each format in its own child process:
   - `thumbs`: one 200×150 frame roughly every 12 seconds (`-r .08`)
   - `bigthumbs`: the same cadence at the source's native resolution (read with `ffmpeg_movie`)
   - `trl` (present, not enabled): a 30-second H.264/AAC trailer cut
5. **Join and hand off.** Waits for every child, then calls a `finish.php` step to mark the job done and releases the lock.

Fork failures send an alert email.

## Requirements (original environment)

- PHP 5 CLI with `pcntl` and the `ffmpeg-php` extension (`ffmpeg.so`)
- `/usr/bin/ffmpeg`
- Two MySQL databases (queue and catalog) reached through `Database.php`
- `queue.ini` with the queue paths and database credentials

## Running it

It processes one queue item per run and is meant to be called on a schedule, for example from cron:

```bash
* * * * * /usr/bin/php /path/to/encode.php >> /var/log/encode.log 2>&1
```

## Notes

Written for PHP 5 and an older FFmpeg: flags such as `-sameq` and `-vpre` have since been removed from FFmpeg, and the `ffmpeg-php` extension is unmaintained. A modern rewrite would use `ffprobe` for dimensions and a job queue instead of a lock file.
