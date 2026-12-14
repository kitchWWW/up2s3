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
  - how many of those will **overwrite** existing objects (and how many are brand new),
  - a per-file list of the changes (`+` new, `~` overwrite; first 50 shown).

  It then **always** asks for confirmation before anything ships.
- **Skips what you tell it to.** A `.up2s3` file in any folder lists patterns to
  leave out, like a simple `.gitignore` (see [Skipping files](#skipping-files-up2s3)).
- **Uploads with `Cache-Control: no-cache`**, so browsers check for a newer copy
  on every load instead of holding a stale one (see [Caching](#caching)).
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
  - If the folder name doesn't exist in the bucket yet, it asks before creating
    a brand-new root folder.
  - If an upload would push **more than 100 files** or **more than 500 MiB**, it
    adds a large-upload warning to the confirmation.

## Example run

```text
Identity    : arn:aws:iam::111879174113:root
Source      : /Users/brian/Documents/cs/web/links
Destination : s3://go.brianellissound.com/links/

Scanning files...
Files considered: 12

Analyzing changes...

  Files to upload : 3
  Total size      : 1.2 MiB
  Overwriting     : 1 existing object(s)
  Brand new       : 2 file(s)

Changes to upload:
  ~ index.html  (overwrite)
  + app.js
  + img/logo.png

Make sure you are in the right folder:
  Source      : /Users/brian/Documents/cs/web/links
  Destination : s3://go.brianellissound.com/links/

Continue with the upload? [y/N] y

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

The `Cache-Control` header set on every upload is `CACHE_CONTROL` (default
`no-cache`), just below it.

The site-index updater that runs when new `.html` pages are detected is set by
`INDEX_UPDATE_SCRIPT` (default
`/Users/brian/Documents/cs/web/index/update.sh`). If that path isn't present on
the machine, the refresh is skipped with a notice and the upload still succeeds.

## Skipping files (.up2s3)

Any folder (the one you run from, or any subfolder) may contain a `.up2s3` file
listing things to skip, one pattern per line. Patterns are relative to the
folder holding that `.up2s3` file:

```text
# comment              ignored
node_modules/          that name at any depth below this folder (file or dir)
*.psd                  any matching file at any depth below this folder
/drafts                anchored: only drafts directly in this folder
assets/raw             contains a slash: anchored to this folder
```

`*` matches across folders (so `**` works too); `?` and `[abc]` also work.
`!` negation is **not** supported (such lines are skipped with a warning).

Skipped folders are never even read: `up2s3` walks the tree itself, pruning
skipped folders, and hands `aws` a temporary tree of symlinks to just the files
that should be considered.

Always skipped, with no `.up2s3` needed: `.claude`, `.git`, `up2s3` and
`upload.sh` in the folder you run from; `.DS_Store` and `.up2s3` files anywhere.

## Caching

Without a `Cache-Control` header, S3 serves files with only `Last-Modified`, and
browsers guess how long to keep them (about 10% of the file's age). A page last
changed three weeks ago can then stay stale in a browser for two days after you
upload a new version, and its JS/CSS stay cached even on reload.

`up2s3` therefore uploads every file with `Cache-Control: no-cache`. Browsers
still keep a copy, but check with the server before using it, which costs a
small `304 Not Modified` when nothing changed. Only files `up2s3` actually
uploads get the header; unchanged files already in the bucket keep whatever they
had.

The go.brianellissound.com CloudFront distribution has its TTLs at 0, so it
already re-checks S3 on every request, and no CloudFront invalidation is needed.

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
- **Asks before creating a new root folder** — if `<folder-name>/` doesn't exist
  in the bucket yet, you're probably in the wrong directory, so it asks before
  going any further.
- **Always asks for confirmation** — after listing the changes, it shows the
  source and destination and waits for a `y`/`yes` before uploading. If the
  upload exceeds **100 files** or **500 MiB** it adds a large-upload warning.
  Both thresholds are configurable near the top of `bin/up2s3` via
  `CONFIRM_FILES` and `CONFIRM_BYTES`.

The prompts read from `/dev/tty`, so piping `y` into `up2s3` doesn't work. To
script it, give it a pseudo-terminal:

```bash
(printf 'y\n'; sleep 8) | script -q /dev/null up2s3
```

## License

MIT — see [LICENSE](LICENSE).
