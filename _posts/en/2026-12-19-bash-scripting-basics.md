---
layout: post
title: "Bash from scratch: shell scripts, sh vs bash, and safe deployments"
date: 2026-12-19
tags: bash shell linux devops deployment
description: "A practical introduction to bash scripting: syntax, quoting, error handling, the differences between sh, dash and bash, and a deployment script with locking, a health check and automatic rollback."
thumbnail: assets/img/posts/bash-scripting-basics/thumbnail.svg
giscus_comments: true
toc:
  sidebar: left
---

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/banner.svg" class="img-fluid rounded z-depth-1" alt="Illustration: a terminal running ./deploy.sh with set -Eeuo pipefail, a developer and a robot" zoomable=true %}

Sooner or later every developer runs into a shell script: a `deploy.sh` in the repository,
an `entrypoint.sh` in a Docker image, a CI pipeline step, a cron job. Those scripts usually
"just work" until someone runs them on a different system, in a different shell,
or with a file name that contains a space.

In this post I collected the basics I think you need to write scripts deliberately:

- what POSIX is and how `sh`, `dash` and `bash` differ (and why it matters for deployments),
- syntax: variables, quoting, conditions, loops, functions,
- error handling (`set -euo pipefail`, `trap`) and its pitfalls,
- a complete deployment script with locking, a health check and automatic rollback,
- tools and books worth starting with.

I ran every example in bash 5.2, in `dash` (which is `/bin/sh` on Debian and Ubuntu)
and in BusyBox `ash` from the Alpine image, and checked the scripts with [ShellCheck](https://www.shellcheck.net/).

## What is POSIX?

The word **POSIX** comes up a lot in this post, so let's start there.

**POSIX** (_Portable Operating System Interface_) is a family of standards describing how a
Unix-like system should behave. The goal is that a program written for one such system can run on
another without being rewritten. The first version came out in 1988 as IEEE standard 1003.1, and
today it is maintained jointly by the [Austin Group](https://www.opengroup.org/austin/)
(IEEE, The Open Group and ISO). The latest edition is POSIX.1-2024.

Among other things, the standard describes:

- **the C programming interface**: system functions such as `open()`, `fork()` or `rename()`,
- **the shell language**: script syntax, i.e. variables, `if`, `case`, loops, pipes and redirections,
- **command-line utilities**: which options `ls`, `grep`, `sed`, `awk`, `find`, `test` and others must support,
- **the environment**: variables such as `PATH` and `HOME`, the directory layout, signals.

POSIX is **a specification, not a program**. You can't "install POSIX". You can, however, write a
POSIX-compliant shell (like `dash`) or a shell that meets the standard and adds extras on top
(like `bash`). In practice Linux is largely POSIX-compliant, although most distributions are not
formally certified. macOS is a certified Unix.

For scripts the takeaway is simple. A script that only uses what the standard describes will run
in any compliant shell: dash on Debian, ash on Alpine, bash, zsh and macOS. Once you reach for a
specific shell's extensions, you tie the script to that shell.

## Shell, sh, bash, dash. What's the difference?

A **shell** is a program that reads commands and runs them. There are several of them:

| Shell           | What it is                                                                                                                                        | Where you meet it                                                           |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `sh`            | Once a specific program (the Bourne shell, 1979), today the name of the language described by POSIX. `/bin/sh` is usually a link to another shell | Everywhere: cron, `Dockerfile` (`RUN`), `Makefile`, `system()` in C and PHP |
| `dash`          | A small, fast POSIX-compliant shell                                                                                                               | `/bin/sh` on Debian and Ubuntu                                              |
| `ash` (BusyBox) | A minimal POSIX shell                                                                                                                             | `/bin/sh` on Alpine Linux (popular Docker images)                           |
| `bash`          | The GNU shell, a superset of `sh` with many extensions (arrays, `[[ ]]`, `local`, …)                                                              | The default interactive shell on most distributions                         |
| `zsh`           | A feature-rich interactive shell                                                                                                                  | The default on macOS (bash on macOS is the old 3.2)                         |

The key takeaway: **`/bin/sh` is not bash**. On my Ubuntu it looks like this:

```text
$ ls -l /bin/sh
lrwxrwxrwx 1 root root 4 /bin/sh -> dash
```

Ubuntu switched `/bin/sh` from bash to dash back in 6.10, mainly for faster boot times
([Ubuntu: Dash as /bin/sh](https://blueprints.launchpad.net/ubuntu/+spec/dash-as-bin-sh)). Alpine has no bash at all
until you install it (`apk add bash`).

### Why does it matter?

Because a script written "for bash" but with a `#!/bin/sh` header will work on your laptop
(if `/bin/sh` is bash there, e.g. on Fedora) and blow up on a server or in a container. Example:

```sh
#!/bin/sh
name="world"
if [[ $name == w* ]]; then echo "starts with w"; fi
arr=(a b c); echo "${arr[1]}"
echo "${name^^}"
```

```text
$ bash bashisms.sh
starts with w
b
WORLD

$ dash bashisms.sh
bashisms.sh: 3: [[: not found
bashisms.sh: 4: Syntax error: "(" unexpected
```

Look at line 3. Dash doesn't know `[[`, so it treated it as the name of a command that doesn't
exist. It reported "not found", took the condition as false and **carried on**. Only the syntax
error on line 4 stopped it. In a deployment script an error like that in a condition can silently
make the wrong branch run.

Constructs that only work in bash are called **bashisms**.

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/bashism-en.svg" class="img-fluid rounded z-depth-1" alt="Two-panel comic: a script with #!/bin/sh and [[ ]] on Ubuntu runs in dash, which does not know [[ ]] and fails with not found; with #!/usr/bin/env bash the same script works" zoomable=true %}

### Bashisms and their POSIX sh equivalents

| Bash                       | POSIX sh                                                            |
| -------------------------- | ------------------------------------------------------------------- |
| `[[ $a == b* ]]`           | `case $a in b*) ... ;; esac`                                        |
| `[[ -n $x && -f $f ]]`     | `[ -n "$x" ] && [ -f "$f" ]`                                        |
| `arr=(a b c)`, `${arr[1]}` | no arrays; `set -- a b c` and `"$2"`                                |
| `function f { ... }`       | `f() { ... }`                                                       |
| `local x=1`                | not in the standard (dash and ash support it)                       |
| `echo -e "a\tb"`           | `printf 'a\tb\n'`                                                   |
| `${var^^}` (uppercase)     | `printf` piped into `tr '[:lower:]' '[:upper:]'` (example below)    |
| `source file`              | `. file`                                                            |
| `$(< file)`                | `$(cat file)`                                                       |
| `{1..5}`                   | a `while` loop with a counter (`seq` is not POSIX either)           |
| `cmd &> file`              | `cmd > file 2>&1`                                                   |
| `read -p "Question: " x`   | `printf 'Question: '; read -r x`                                    |
| `set -o pipefail`          | only in POSIX since the 2024 edition; Ubuntu's dash 0.5.12 lacks it |

The same logic, portable:

```sh
#!/bin/sh
name="world"
case $name in w*) echo "starts with w" ;; esac
set -- a b c; echo "$2"
printf '%s\n' "$name" | tr '[:lower:]' '[:upper:]'
```

A separate note on `echo`: its behaviour differs between shells. Without `-e`, bash doesn't turn
`\t` into a tab, while dash always does (and doesn't know `-e`, so it would print it as text).
`printf` behaves the same everywhere, so prefer it in scripts.

```text
$ bash -c 'echo "a\tb"'
a\tb
$ dash -c 'echo "a\tb"'
a	b
```

### Which shell should you pick?

My rule of thumb:

- **`#!/bin/sh` + pure POSIX** when the script must run anywhere: `entrypoint.sh` in
  Alpine and other minimal images, install scripts (`curl ... | sh`), package hooks.
- **`#!/usr/bin/env bash`** when you control the environment (server, CI, developer tooling)
  and want arrays, `[[ ]]` or `pipefail`. `env` finds bash on the `PATH`, which matters
  on macOS with bash from Homebrew or on NixOS.
- **Never** bashisms under a `#!/bin/sh` header.

The [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html) goes further:
in Google's projects bash is the only shell allowed for executables, and a script longer than about 100 lines or with
complex logic should be rewritten in Python or another "real" language. Good advice. The shell is
great at gluing programs together and poor at processing data.

## Your first script

```bash
#!/usr/bin/env bash
# hello.sh - first script
echo "Hello, $USER! Today is $(date +%A)."
```

The first line is the **shebang**. It tells the system which interpreter runs the file.
You can run a script in three ways, and each behaves a little differently:

```bash
chmod +x hello.sh
./hello.sh        # uses the interpreter from the shebang, in a new process
bash hello.sh     # forces bash, the shebang is ignored
source hello.sh   # (or ". hello.sh") runs in the CURRENT shell
```

The last one matters: `source` does not start a new process, so variables and `cd` from the
script stay in your session. That's how `.env` files or `~/.bashrc` get loaded. Also watch out for
`sh deploy.sh`. It runs the script in `/bin/sh` (dash on Ubuntu) even if the shebang says `bash`.

## Variables and quoting

```bash
name="Tomasz"          # no spaces around "="!
greeting="Hello, $name"
today=$(date +%F)      # command substitution
count=$((2 + 3))       # arithmetic

echo "$greeting, today is $today, result: $count"
```

**The most important scripting rule: quote your variables.** Without quotes the shell splits the
value into words on spaces and expands patterns like `*`:

```bash
file="annual report.txt"
touch "$file"

rm $file      # wrong: tries to remove "annual" and "report.txt"
rm "$file"    # right
```

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/quoting-en.svg" class="img-fluid rounded z-depth-1" alt="Two-panel comic: rm $file without quotes cuts the name annual report.txt in two with scissors; with the quoted rm '$file' the name stays in one piece" zoomable=true %}

Double quotes expand variables, single quotes don't:

```bash
echo "User: $USER"   # User: tomasz
echo 'User: $USER'   # User: $USER
```

### Parameter expansion

One of the most useful things in deployment scripts. It gives you default values and validation
without any `if`s. All of the forms below are POSIX, so they work in `sh` too:

```bash
env="${APP_ENV:-production}"     # default value when the variable is empty/unset
: "${DB_HOST:?DB_HOST is missing}" # abort the script with a message when it's missing

path="/var/www/app/release.tar.gz"
echo "${path##*/}"    # release.tar.gz  (strip the longest prefix up to "/", i.e. basename)
echo "${path%/*}"     # /var/www/app    (strip the shortest suffix from "/", i.e. dirname)
echo "${path%.tar.gz}" # /var/www/app/release
echo "${#path}"       # string length
```

The colon at the start of the `:?` line is a built-in command that does nothing. We only need it
so that the shell expands `${DB_HOST:?...}` and, if the variable is empty, aborts the script with
the given message.

### Script parameters

```bash
#!/usr/bin/env bash
echo "Script name: $0"
echo "First argument: $1"
echo "Number of arguments: $#"
echo "All arguments: $*"
echo "Exit code of the last command: $?"
echo "PID of this script: $$"
```

When you pass arguments on, always write `"$@"` (quoted). Every argument then stays
a separate word, even if it contains spaces.

## Exit codes: how commands say "it worked"

Every command ends with an exit code: `0` means success, anything else is an error.
All conditional logic in the shell is built on top of that:

```bash
if grep -q "ERROR" app.log; then
  echo "There are errors in the log"
fi

mkdir -p build && echo "Directory ready"   # run the second if the first succeeded
ping -c1 example.com || echo "No network"  # run the second if the first FAILED
```

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/exit-codes-en.svg" class="img-fluid rounded z-depth-1" alt="Comic: an echo $? quiz show where the true, false, grep -q and curl -f commands hold up cards with exit codes 0, 1, 1 and 22, and the host reminds everyone that 0 means success" zoomable=true %}

## Conditions: `[ ]`, `[[ ]]` and `case`

`[` is actually a command (another name for the `test` command), so it needs spaces around the
brackets and quotes around variables.
`[[ ]]` is a bash keyword. It is safer (no word splitting, supports `&&`, `||`,
patterns and regular expressions), but it doesn't exist in POSIX sh.

```bash
# POSIX - works everywhere
if [ -f "$config" ] && [ "$env" = "production" ]; then
  echo "Production config"
fi

# bash
if [[ -f $config && $env == prod* ]]; then
  echo "Production config"
fi

if [[ $version =~ ^v([0-9]+)\.([0-9]+)$ ]]; then
  echo "major=${BASH_REMATCH[1]} minor=${BASH_REMATCH[2]}"
fi
```

The most common tests:

| Test      | Meaning                                   |
| --------- | ----------------------------------------- |
| `-f file` | exists and is a regular file              |
| `-d dir`  | exists and is a directory                 |
| `-x file` | is executable                             |
| `-z "$s"` | string is empty                           |
| `-n "$s"` | string is not empty                       |
| `a = b`   | strings are equal (single `=` in `[ ]`)   |
| `a -eq b` | numbers are equal (`-ne -lt -le -gt -ge`) |

`case` is perfect for choosing one of many options (and it's portable):

```bash
case $1 in
  start)   start_app ;;
  stop)    stop_app ;;
  restart) stop_app; start_app ;;
  *)       echo "Usage: $0 {start|stop|restart}" >&2; exit 2 ;;
esac
```

## Loops

```bash
for server in web1 web2 web3; do
  echo "Deploying to $server"
done

for file in ./logs/*.log; do
  [ -e "$file" ] || continue   # with no matches, the pattern stays a literal "*.log"
  gzip "$file"
done

for ((i = 1; i <= 3; i++)); do   # C-style syntax, bash only
  echo "Attempt $i"
done
```

Reading a file line by line. It's easy to get wrong, so remember this pattern:

```bash
while IFS= read -r line; do
  echo "Server: $line"
done < servers.txt
```

`IFS=` keeps leading and trailing whitespace, and `-r` stops `\` from being interpreted.
**Don't** iterate over the output of `ls` (`for f in $(ls)`). It breaks on names with spaces.

## Functions

```bash
log() {
  printf '[%s] %s\n' "$(date '+%F %T')" "$*" >&2
}

backup_db() {
  local db=$1
  local target="/backups/${db}_$(date +%F).sql.gz"
  log "Backing up database $db to $target"
  pg_dump "$db" | gzip > "$target"
}

backup_db shop
```

A few rules:

- Functions take arguments just like a script: `$1`, `$2`, `"$@"`.
- `local` scopes a variable to the function. Without it every variable is global.
- `return` only returns an **exit code** (0–255). You "return" a value with `echo`
  and capture it with `$(function)`.
- Write logs to **stderr** (`>&2`) and data to stdout. That way `result=$(function)`
  won't capture your messages along the way.

## Arrays (bash only)

```bash
servers=("web1" "web2" "db 1")
servers+=("web3")

echo "Number of servers: ${#servers[@]}"
for s in "${servers[@]}"; do   # quoted "${arr[@]}": "db 1" stays a single element
  echo "-> $s"
done

declare -A ports=([web]=80 [api]=8080)   # associative array (bash 4+)
echo "The API listens on ${ports[api]}"
```

Arrays are a good way to build commands with options safely:

```bash
rsync_opts=(-az --delete --exclude ".git")
[[ $DRY_RUN == true ]] && rsync_opts+=(--dry-run)
rsync "${rsync_opts[@]}" ./build/ "deploy@server:/srv/app/"
```

## Error handling: "strict mode"

By default bash **ignores errors** and keeps running the next commands. In a deployment script
that's a recipe for disaster:

```bash
cd /srv/app/releases/new-version   # directory doesn't exist → error, but we keep going...
rm -rf ./*                          # ...and wipe the current directory
```

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/bash-strict-mode-en.svg" class="img-fluid rounded z-depth-1" alt="Two-panel comic: without set -e the robot keeps going after a failed cd and runs rm -rf ./*, deleting files while the developer screams; with set -Eeuo pipefail the script stops at the first error, the robot says stop and the developer is relieved" zoomable=true %}

That's why almost every script I write starts with:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
```

| Option        | Effect                                                                  |
| ------------- | ----------------------------------------------------------------------- |
| `-e`          | exit the script when a command fails                                    |
| `-u`          | error on use of an unset variable (a typo in a name won't slip through) |
| `-o pipefail` | a pipeline fails if **any** command in it fails                         |
| `-E`          | the `ERR` trap also fires inside functions                              |

Without `pipefail` the pipeline `pg_dump shop | gzip > backup.gz` "succeeds" even when `pg_dump`
dies. Only the exit code of the last command (`gzip`) counts. You end up with an empty backup
and zero warnings.

### `set -e` pitfalls worth knowing

`set -e` is not a magic shield. I checked it with a simple script:

```bash
#!/usr/bin/env bash
set -euo pipefail

f() { false; echo "still running in f"; }
if f; then echo "f returned success"; fi

local_test() { local out=$(false); echo "local masks the error: out='$out'"; }
local_test
```

```text
still running in f
f returned success
local masks the error: out=''
```

1. **In a condition (`if`, `&&`, `||`, `!`) `set -e` is disabled**, including inside a function
   called from that condition. The `false` inside `f` didn't stop anything, and `if` saw the exit
   code of the last command (`echo`), i.e. success.
2. **`local x=$(command)` hides the error**, because the exit code comes from `local`, not from the
   command. Split declaration and assignment: `local out; out=$(command)`.
3. In bash, commands inside `$(...)` don't inherit `-e` by default. With `out=$(false; echo ok)`
   the `false` failure goes unnoticed and `out` equals `ok`. `shopt -s inherit_errexit`
   (bash 4.4+) fixes that.

Conclusion: strict mode is a safety net, not a replacement for explicit error checks in the
places that really matter.

### `trap`: cleaning up after yourself

`trap` runs code when the script receives a signal or exits:

```bash
tmp_dir=$(mktemp -d)
trap 'rm -rf -- "$tmp_dir"' EXIT   # always runs: on success, on error and on Ctrl+C

curl -fsSL "$url" -o "$tmp_dir/app.tar.gz"
# ...
```

The most important traps:

- `EXIT`: whenever the script ends (also through `exit` and a `set -e` failure),
- `ERR`: when a command fails (good for logging the line number),
- `INT`, `TERM`: Ctrl+C and a stop request (e.g. `kill`).

Watch out for a difference between shells: bash runs the `EXIT` trap after Ctrl+C and `kill` too,
but dash doesn't. In a POSIX script add `trap 'exit 1' INT TERM` separately, so the cleanup always
runs.

One thing that caught me while writing the example for this post:
**`exit 1` does not fire the `ERR` trap**, because `exit` is not a "failed command". If your
deployment rollback lives in `trap ... ERR` and you report errors with `die() { ...; exit 1; }`,
the rollback **will not run**. Put cleanup and rollback logic in `EXIT`.

## Bash in deployment practice

Now let's put it all together into a script that could deploy an application to a server. It uses
the popular **release + symlink** pattern:

```text
/srv/myapp/
├── current -> releases/20261219113421   # the web server points at this link
└── releases/
    ├── 20261219113420
    └── 20261219113421
```

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/deploy-en.svg" class="img-fluid rounded z-depth-1" alt="Three-panel comic: a second robot waits at a door locked by flock, a doctor robot health-checks a sick server returning 503, and the rollback turns the current signpost back to the previous release" zoomable=true %}

Every deployment goes into a new directory, and at the end we switch the `current` link.
Going back to the previous version is just pointing the link back.

What the script has to do:

1. Prevent two deployments running at once (an `flock` lock).
2. Unpack the package into a new directory.
3. Switch the symlink.
4. Check that the application responds (a health check with retries).
5. If anything goes wrong: **automatically roll back** to the previous version.
6. Remove old releases, keeping the last few.
7. Offer a `-n` (dry-run) mode that only prints what would be done.

```bash
#!/usr/bin/env bash
#
# deploy.sh - deploys an application package using "release + symlink".
# Usage: ./deploy.sh [-n] <path-to-package.tar.gz>

set -Eeuo pipefail
shopt -s inherit_errexit

readonly APP_DIR="${APP_DIR:-/srv/myapp}"
readonly RELEASES_DIR="$APP_DIR/releases"
readonly CURRENT_LINK="$APP_DIR/current"
readonly KEEP_RELEASES="${KEEP_RELEASES:-5}"
readonly HEALTHCHECK_CMD="${HEALTHCHECK_CMD:-curl -fsS http://localhost:8080/health}"
readonly LOCK_FILE="${LOCK_FILE:-/tmp/myapp-deploy.lock}"

DRY_RUN=false
NEW_RELEASE=""
PREVIOUS_RELEASE=""

log()  { printf '[%s] %s\n' "$(date '+%F %T')" "$*" >&2; }
die()  { log "ERROR: $*"; exit 1; }

run() {
  if [[ $DRY_RUN == true ]]; then
    log "(dry-run) $*"
  else
    "$@"
  fi
}

usage() {
  cat >&2 <<USAGE
Usage: ${0##*/} [-n] <package.tar.gz>
  -n   dry-run: only show what would be done
USAGE
  exit 2
}

DEPLOY_DONE=false

on_error() {
  log "Command failed on line $1 (code $2)"
}

on_exit() {
  local exit_code=$?
  if [[ $exit_code -ne 0 && $DEPLOY_DONE == false && $DRY_RUN == false ]]; then
    if [[ -n $PREVIOUS_RELEASE ]]; then
      log "Restoring previous release: $PREVIOUS_RELEASE"
      ln -sfn "$PREVIOUS_RELEASE" "$CURRENT_LINK"
    fi
    if [[ -n $NEW_RELEASE && -d $NEW_RELEASE ]]; then
      rm -rf -- "$NEW_RELEASE"
    fi
  fi
  exit "$exit_code"
}

trap 'on_error $LINENO $?' ERR
trap on_exit EXIT

healthcheck() {
  local attempt
  for attempt in {1..5}; do
    if $HEALTHCHECK_CMD >/dev/null 2>&1; then
      log "Health check OK (attempt $attempt)"
      return 0
    fi
    log "Health check failed (attempt $attempt), waiting..."
    sleep 2
  done
  return 1
}

cleanup_old_releases() {
  local old
  # Directory names are timestamps, so sorting by name = sorting by date.
  # Skip the KEEP_RELEASES newest ones.
  find "$RELEASES_DIR" -mindepth 1 -maxdepth 1 -type d | sort -r |
    tail -n +"$((KEEP_RELEASES + 1))" |
    while IFS= read -r old; do
      log "Removing old release: $old"
      run rm -rf -- "$old"
    done
}

main() {
  while getopts ':n' opt; do
    case $opt in
      n) DRY_RUN=true ;;
      *) usage ;;
    esac
  done
  shift $((OPTIND - 1))
  [[ $# -eq 1 ]] || usage

  local package=$1
  [[ -f $package ]] || die "Package not found: $package"

  # One deployment at a time: file descriptor 9 holds the lock until the script ends
  exec 9>"$LOCK_FILE"
  flock -n 9 || die "Another deployment is in progress"

  local timestamp
  timestamp=$(date '+%Y%m%d%H%M%S')
  NEW_RELEASE="$RELEASES_DIR/$timestamp"

  if [[ -L $CURRENT_LINK ]]; then
    PREVIOUS_RELEASE=$(readlink -f "$CURRENT_LINK")
  fi

  log "Unpacking $package into $NEW_RELEASE"
  run mkdir -p "$NEW_RELEASE"
  run tar -xzf "$package" -C "$NEW_RELEASE"

  log "Switching symlink $CURRENT_LINK"
  run ln -sfn "$NEW_RELEASE" "$CURRENT_LINK"

  if [[ $DRY_RUN == false ]]; then
    healthcheck || die "Application is not responding after deployment"
  fi

  DEPLOY_DONE=true
  cleanup_old_releases
  log "Deployed: $NEW_RELEASE"
}

main "$@"
```

### What's going on and why

- **Configuration through environment variables with defaults**
  (`${APP_DIR:-/srv/myapp}`). The same script works locally, on staging and in production,
  and `readonly` protects against accidental overwrites.
- **`main "$@"` at the end of the file.** Bash reads a script while executing it. If someone
  replaces the file while it runs (e.g. `git pull` in the script's directory), the script may
  execute "half old, half new" code. When all the logic lives in functions, bash first reads every
  definition and only then calls them.
- **`flock`**: `exec 9>file` opens a file descriptor and `flock -n 9` tries to lock it without
  waiting. The lock is released automatically when the process ends, even if it gets killed.
  A second deployment started at the same time fails immediately.
- **`ln -sfn`** replaces an existing symlink (`-f`) and doesn't descend into the directory it points
  to (`-n`). Without `-n` the new link would land _inside_ the old directory.
  Under the hood `ln` removes the old link and creates a new one, so for a split second there is
  no link at all. If you need a fully atomic swap, create a temporary link and move it:
  `ln -sfn "$NEW_RELEASE" current.tmp && mv -T current.tmp current`. `mv` is a single `rename(2)`
  call that swaps the link in one step.
- **Rollback in `trap ... EXIT`**, not in `ERR`. As described above, `die` ends the script with
  `exit 1`, which `ERR` would miss. The `DEPLOY_DONE` flag makes sure rollback doesn't kick in after
  a successful deployment (e.g. if an error only happened during cleanup).
- **A health check with retries.** The application needs a moment to start, so a single failed
  attempt is no reason to panic yet. `$HEALTHCHECK_CMD` is deliberately unquoted here, so the
  shell splits the string into a command and its arguments. This shortcut works for simple
  commands and is a conscious exception to the quoting rule.
- **`run`** wraps commands that change the system. In `-n` mode it only prints them.
- **`getopts`** is a built-in, portable option parser.

This is what a deployment with a failing health check looks like:

```text
$ HEALTHCHECK_CMD=false ./deploy.sh app.tar.gz
[2026-12-19 11:34:23] Unpacking app.tar.gz into /srv/myapp/releases/20261219113423
[2026-12-19 11:34:23] Switching symlink /srv/myapp/current
[2026-12-19 11:34:23] Health check failed (attempt 1), waiting...
...
[2026-12-19 11:34:33] ERROR: Application is not responding after deployment
[2026-12-19 11:34:33] Restoring previous release: /srv/myapp/releases/20261219113421
```

And this is a broken package. Here `set -e` and the `ERR` trap with the line number kicked in.
Line 27 is the `"$@"` inside the `run` function, because that's where `tar` actually ran:

```text
tar: Error is not recoverable: exiting now
[2026-12-19 11:34:33] Command failed on line 27 (code 2)
[2026-12-19 11:34:33] Restoring previous release: /srv/myapp/releases/20261219113421
```

I'll admit the first version of this script had two bugs that only showed up in testing.
The rollback lived in `trap ERR` (so it never ran). On top of that I picked old releases with
`ls -t`, i.e. by modification time. But when extracting, `tar` sets the directory's
date to the one stored in the archive, i.e. when the package was built. So the "oldest" directory
turned out to be the one just deployed, and the script deleted it.
The moral: **deployment scripts need testing too**, ideally against a throwaway directory with a
swapped-in `HEALTHCHECK_CMD`.

### Idempotency

A good deployment script can safely run several times in a row. A few habits that help:

```bash
mkdir -p "$dir"                        # doesn't fail when the directory exists
ln -sfn "$target" "$link"              # overwrites an existing link
rm -f -- "$file"                       # doesn't fail when the file is missing
grep -qxF "$line" "$file" || echo "$line" >> "$file"   # append a line only once
id deploy &>/dev/null || useradd --system deploy        # create the user if missing
```

## Where you meet sh and where bash in deployments

This is where the differences between shells bite most often.

### Docker: `entrypoint.sh` in pure POSIX sh

Alpine-based images have no bash, and the `RUN` instruction in a `Dockerfile` uses `/bin/sh -c`
by default. That's why container start-up scripts are best written portably:

```sh
#!/bin/sh
# entrypoint.sh - POSIX sh, works on Alpine (BusyBox ash), Debian (dash) and everywhere else
set -eu

: "${APP_ENV:=production}"
: "${DATABASE_URL:?DATABASE_URL is required}"

log() { printf '[entrypoint] %s\n' "$*" >&2; }

wait_for() {
  # POSIX has no "local", so these are global variables; pick names carefully
  host=$1 port=$2 tries=0
  until nc -z "$host" "$port" 2>/dev/null; do
    tries=$((tries + 1))
    if [ "$tries" -ge 30 ]; then
      log "Service $host:$port is not responding"
      return 1
    fi
    sleep 1
  done
}

log "Environment: $APP_ENV"

if [ "${RUN_MIGRATIONS:-false}" = "true" ]; then
  log "Running migrations"
  ./bin/migrate
fi

# exec replaces the shell with the application process: signals (SIGTERM) go straight to it
exec "$@"
```

The most important line is `exec "$@"`. Without `exec` the shell stays PID 1 in the container, and
it doesn't forward `SIGTERM` to the application. `docker stop` then waits 10 seconds and kills the
container forcibly, without cleanly closing connections. You can call `wait_for`, e.g. as
`wait_for db 5432`, before the migrations.

If you need bash in a `Dockerfile` (e.g. for `pipefail` in `RUN curl ... | tar ...`),
set it explicitly:

```dockerfile
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
RUN curl -fsSL https://example.com/tool.tar.gz | tar -xz -C /usr/local/bin
```

{% include figure.liquid path="assets/img/posts/bash-scripting-basics/alpine-entrypoint-en.svg" class="img-fluid rounded z-depth-1" alt="Two-panel comic: an Alpine container with an entrypoint.sh starting with #!/bin/bash fails because there is no bash; with #!/bin/sh the ash robot starts the server" zoomable=true %}

### GitHub Actions

A `run:` step on Linux runners without an explicit shell runs as `bash -e {0}`, i.e.
**without `pipefail`**. Only an explicit `shell: bash` gives you
`bash --noprofile --norc -eo pipefail {0}`
([runner docs](https://github.com/actions/runner/blob/main/docs/adrs/0277-run-action-shell-options.md)).
The easiest fix is to set it once for the whole workflow:

```yaml
defaults:
  run:
    shell: bash

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/deploy.sh -n build/app.tar.gz
```

### Makefile and cron

- **`make`** runs every recipe line in `/bin/sh`, and each one in a **separate** shell.
  A `cd` on one line has no effect on the next. Switch to bash with `SHELL := /bin/bash`,
  and `.SHELLFLAGS := -eu -o pipefail -c` adds strict mode.
- **`cron`** uses `/bin/sh` and a very minimal `PATH`. In scripts run from cron, use full paths
  or set `PATH` at the top. Also remember that `%` has a special meaning in a crontab and must be
  escaped with `\`.

## Tools worth having

- **[ShellCheck](https://www.shellcheck.net/)**: a linter that catches unquoted variables,
  bashisms under `#!/bin/sh` and dozens of other pitfalls. Every message (`SC2086` etc.) has a wiki
  page with an explanation. Install it from your distribution's repository or run it without
  installing:

  ```bash
  docker run --rm -v "$PWD":/mnt koalaman/shellcheck:stable deploy.sh
  ```

  For `bashisms.sh` from the beginning of this post, ShellCheck points out the problem right away:

  ```text
  In bashisms.sh line 3:
  if [[ $name == w* ]]; then echo "starts with w"; fi
     ^---------------^ SC3010 (warning): In POSIX sh, [[ ]] is undefined.
  ```

- **`checkbashisms`** (the `devscripts` package on Debian/Ubuntu) looks for bashisms in `#!/bin/sh` scripts.
- **[shfmt](https://github.com/mvdan/sh)** formats scripts (think Prettier for the shell).
- **`bash -n script.sh`** checks the syntax without running anything.
- **`bash -x script.sh`** (or `set -x` inside) prints every command before running it.
  It's the basic debugging tool. `export PS4='+ ${BASH_SOURCE}:${LINENO}: '` makes the output
  easier to read.
- **Testing in dash**: `dash script.sh` is the fastest portability check.
  `bash --posix` is not enough, because it doesn't flag most bashisms.

## Books and resources

While researching this post, these turned out to be the most useful:

**Free, online:**

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/): the official docs,
  including the [list of differences from the Bourne shell](https://www.gnu.org/software/bash/manual/html_node/Major-Differences-From-The-Bourne-Shell.html).
- [BashGuide and BashFAQ on the Wooledge Wiki](https://mywiki.wooledge.org/BashGuide): in my opinion
  the best free resource. The wiki also has a [list of bashisms and their equivalents](https://mywiki.wooledge.org/Bashism)
  and [BashPitfalls](https://mywiki.wooledge.org/BashPitfalls).
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html): conventions
  and hints on when the shell stops being a good choice.
- [POSIX Shell Command Language specification](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html):
  when you want to know what will _definitely_ work in `sh`.
- [The Linux Command Line](https://linuxcommand.org/tlcl.php) (William Shotts): a free PDF book,
  perfect for getting started. It goes from terminal basics all the way to writing scripts.

**Books:**

- _bash Cookbook_, 2nd edition (Carl Albing, JP Vossen, O'Reilly 2017): ready-made solutions to
  typical problems.
- [_bash Idioms_](https://www.oreilly.com/library/view/bash-idioms/9781492094746/) (Carl Albing,
  JP Vossen, O'Reilly 2022): a short book on writing readable, idiomatic bash. A good "second step"
  after the basics.
- _Classic Shell Scripting_ (Arnold Robbins, Nelson Beebe, O'Reilly): a classic on portable
  scripting and Unix tools. It predates bash 4 and 5, so you won't find the newer features there.
- _Linux Command Line and Shell Scripting Bible_ (Richard Blum, Christine Bresnahan, Wiley):
  a big compendium, better for looking things up than for reading cover to cover.

When picking a book, check the publication year. Some classics were written before bash 4,
so you won't find e.g. associative arrays in them.

## Summary

A cheat sheet to finish:

1. **`/bin/sh` is not bash.** Using bashisms? Write `#!/usr/bin/env bash`.
   Targeting Alpine or an install script? Write pure POSIX and test in `dash`.
2. **Quote your variables**: `"$var"`, `"$@"`, `"${arr[@]}"`.
3. **`set -Eeuo pipefail`** to start, but remember its holes (`if f`, `local x=$(...)`).
4. **Cleanup and rollback in `trap ... EXIT`**, logging in `trap ... ERR`.
5. **Deployment scripts**: a lock (`flock`), releases in separate directories + a symlink,
   a health check, dry-run, idempotent commands, logic in functions and `main "$@"` at the end.
6. **`exec "$@"`** in `entrypoint.sh`.
7. **ShellCheck** in your editor and in CI.
8. Script grows past ~100 lines or starts processing data? Consider Python.
