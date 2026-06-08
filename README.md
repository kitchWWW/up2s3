# up2s3

A tiny command-line tool that uploads **every file in the current folder** to an
S3 bucket, into a subfolder named after the current directory.

Run it inside `/Users/you/Documents/cs/web/links` and it uploads to:

```
s3://go.brianellissound.com/links/   ->  https://go.brianellissound.com/links/index.html
```

It is a safe, generalized replacement for per-folder `upload.sh` scripts.

## What it does

- Uploads the contents of the current working directory to
  `s3://go.brianellissound.com/<folder-name>/`, where `<folder-name>` is the
  basename of the directory you run it in.
- Uses `aws s3 sync` **without `--delete`**, so it is strictly *additive*: it
  only adds new or changed files. It **never deletes or replaces anything
  outside the target subfolder**, and never removes anything from the bucket.
- Before uploading, it prints diagnostics:
  - how many files will be uploaded,
  - their total size,
  - how many of those will **overwrite** existing objects (and how many are brand new).
- **Auto-refreshes the site index.** If the upload introduces any *brand-new*
  `.html` pages (a new key, not just a changed file), it runs the site-index
  updater afterwards to regenerate the root `index.html` link list. Overwriting
  an existing page does not trigger it, since the listing is unchanged.
- Clear, friendly error handling for the common AWS failure modes: AWS CLI not
  installed, not logged in / no credentials, expired tokens, access denied,
  missing bucket, and clock skew.
- **Guards against accidental mass uploads:**
  - Refuses to run from your home directory, the standard macOS folders
    directly under it (`Desktop`, `Documents`, `Downloads`, …), or any
    directory that sits directly under `/` (e.g. `/Users`, `/Applications`).
    Run it from inside the specific subfolder you actually want to publish.
  - If an upload would push **more than 100 files** or **more than 500 MiB**, it
    prints the source/destination and asks you to confirm before anything ships.

## Example run

```text
Identity    : arn:aws:iam::111879174113:root
Source      : /Users/brian/Documents/cs/web/links
Destination : s3://go.brianellissound.com/links/

Analyzing changes...

  Files to upload : 3
  Total size      : 1.2 MiB
  Overwriting     : 1 existing object(s)
  Brand new       : 2 file(s)

Uploading (additive only, no deletes)...

Done. Synced /Users/brian/Documents/cs/web/links -> s3://go.brianellissound.com/links/
If this folder serves a website: https://go.brianellissound.com/links/index.html
```

## Requirements

- [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
  (`brew install awscli`)
- Configured AWS credentials with `s3:PutObject` (and `s3:ListBucket` for the
  overwrite diagnostics) on the target bucket. Set up with `aws configure` or
  `aws sso login`.

## Install

```bash
git clone https://github.com/kitchWWW/up2s3.git
cd up2s3
# put it anywhere on your PATH:
ln -s "$PWD/bin/up2s3" /opt/homebrew/bin/up2s3
# or: cp bin/up2s3 /opt/homebrew/bin/up2s3
```

## Usage

```bash
cd /path/to/the/folder/you/want/to/upload
up2s3
```

That's it — no arguments. The destination subfolder is derived from the folder name.

## Configuration

The target bucket is hardcoded near the top of `bin/up2s3`:

```bash
BUCKET="go.brianellissound.com"
```

Excluded patterns (`.git`, `.claude`, `.DS_Store`, `up2s3`, `upload.sh`) are
defined just below it in the `EXCLUDES` array.

The site-index updater that runs when new `.html` pages are detected is set by
`INDEX_UPDATE_SCRIPT` (default
`/Users/brian/Documents/cs/web/index/update.sh`). If that path isn't present on
the machine, the refresh is skipped with a notice and the upload still succeeds.

## Safety

`up2s3` runs `aws s3 sync` **without `--delete`**. By design it can only add or
overwrite objects *within* the `<folder-name>/` prefix. It cannot delete data,
and it cannot touch any other prefix in the bucket.

To guard against pointing it at the wrong place, it also:

- **Refuses to run from top-level folders** — your home directory, the standard
  macOS folders directly under it (`Desktop`, `Documents`, `Downloads`,
  `Library`, `Movies`, `Music`, `Pictures`, `Public`, `Applications`), and any
  directory that is a direct child of `/`. These almost always hold huge or
  unrelated trees, so running there is treated as a mistake.
- **Asks for confirmation on large uploads** — if the planned upload exceeds
  **100 files** or **500 MiB**, it shows the source and destination and waits
  for a `y`/`yes` before uploading. Both thresholds are configurable near the
  top of `bin/up2s3` via `CONFIRM_FILES` and `CONFIRM_BYTES`.

## License

MIT — see [LICENSE](LICENSE).
