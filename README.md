# multiconfigdir

Run several AI coding sessions (Claude Code, Gemini/Antigravity, VSCode,
VSCodium) that are **genuinely separate** on a single machine.

## How it works

Every **slot** gets its own `HOME` under
`~/.local/share/multiconfigdir/slots/<slot>/home`. Its contents are symlinks
back to your real HOME — so `.bashrc`, `.gitconfig`, `.ssh` and `Documents`
stay exactly the same — **except** for these paths, which are private per slot:

```
.claude   .claude.json   .gemini   .vscode   .vscode-oss
.config/Code   .config/VSCodium   .config/Antigravity
.cache/claude-cli-nodejs
```

The result: sessions, history and conversations never collide between slots,
while credentials are copied once at slot creation so you don't have to log in
again. VSCode extensions are copied as *hardlinks*, so the extra disk usage is
effectively zero.

## Usage

```bash
./multiconfigdir install       # symlink into ~/.local/bin, seed config, fix PATH

multiconfigdir term 1 claude ~/projects/api     # Claude Code session 1
multiconfigdir term 2 claude ~/projects/web     # Claude Code session 2, independent
multiconfigdir term 1 gemini ~/projects/api     # Gemini / Antigravity in slot 1
multiconfigdir code 1 ~/projects/api            # VSCode instance, slot 1
multiconfigdir codium 2 ~/projects/web          # VSCodium instance, slot 2
multiconfigdir term backend claude              # any slot name works, not just numbers
```

`install` also takes care of PATH: it adds `~/.local/bin` to `~/.bashrc` (once,
idempotently) so **new terminals work immediately, without logging out**.

For the shell you are **already in**, source the script — a child process
cannot change its parent shell's PATH, so this is the only way:

```bash
. ./multiconfigdir install     # note the leading dot
```

Other commands:

| command | what it does |
|---|---|
| `multiconfigdir list` | list slots with size and detected AIs |
| `multiconfigdir ps` | running processes, grouped by slot |
| `multiconfigdir stop <slot>` / `stop-all` | stop a slot |
| `multiconfigdir refresh [slot]` | re-sync symlinks after the real HOME changed |
| `multiconfigdir remove <slot>` | delete a slot permanently |
| `multiconfigdir desktop [n]` | create `.desktop` launchers for the XFCE menu |
| `multiconfigdir doctor` | check binaries and configuration |
| `multiconfigdir exec <slot> -- <cmd...>` | run any command inside a slot, in the foreground |

## Accounts and login

When a slot is created, `multiconfigdir` copies `.claude/.credentials.json`,
`.claude/settings.json` and `.claude.json` from your real HOME into it (the
latter as `.claude/.claude.json`, where Claude looks for it in a slot). So the
first time you open `code` in a new slot, **Claude Code is already signed in
with your current account**. That is intentional — it saves you a login round
trip. Sessions, history and projects are *not* copied; those stay separate,
which is the whole point of a slot.

The login lives in a plain file, not in the VSCode or system keyring, so the
isolation actually holds. (A keyring would be shared by every slot.)

### Using a different account in a slot

Sign out inside that slot's VSCode, then sign in as the other account. Only the
slot is affected: its `.claude/` is a real directory, not a symlink, so your
real HOME login is never touched.

To have a slot start **signed out** instead, delete its seeded credentials
before the first launch:

```bash
multiconfigdir code 2 ~/projects/web     # creates the slot
multiconfigdir stop 2
rm ~/.local/share/multiconfigdir/slots/slot-2/home/.claude/.credentials.json
multiconfigdir code 2 ~/projects/web     # now it asks you to sign in
```

### What new slots inherit

Every slot is seeded from your **real HOME**, never from another slot. So after
you switch slot 1 to a second account, a slot created later still starts on your
original account:

| | account |
|---|---|
| real HOME | A — never modified by slots |
| `slot-1`, after you signed out and back in | B |
| `slot-2`, created afterwards | A again (seeded fresh) |

### Caveat: sharing one account across slots

Right after creation a slot holds a *copy* of the same OAuth token as your real
HOME. Refresh tokens normally rotate when used, so two places using the same
token can invalidate each other — you may occasionally be asked to sign in again
in the original or in the slot. If you plan to run several slots in parallel for
real work, give each slot its own account.

## Launchers that wait for the process

Some launchers hold on to the process they start: an app launcher, a systemd
unit, a supervisor. An app that returns at once looks to them like one that
exited. `code`, `codium` and `term` detach (`setsid … &`), so for these use
`exec`, which runs the command in the foreground with the slot's environment:

```bash
multiconfigdir exec office -- /usr/share/codium/codium --new-window ~/projects/web
```

Give it the real Electron binary (`/usr/share/codium/codium`,
`/usr/share/code/code`), not the `bin/codium` wrapper: that one detaches too.

## XFCE shortcuts

```bash
multiconfigdir desktop 3    # menu entries for slots 1..3
```

Then **Settings → Keyboard → Application Shortcuts → Add**:

| command | suggested key |
|---|---|
| `~/.local/bin/multiconfigdir term 1 claude` | `Super+1` |
| `~/.local/bin/multiconfigdir term 2 claude` | `Super+2` |
| `~/.local/bin/multiconfigdir term 1 gemini` | `Super+G` |
| `~/.local/bin/multiconfigdir code 1` | `Super+C` |

Or from the CLI:

```bash
xfconf-query -c xfce4-keyboard-shortcuts -n -t string \
  -p "/commands/custom/<Super>1" -s "$HOME/.local/bin/multiconfigdir term 1 claude"
```

## Configuration

`~/.config/multiconfigdir/config`:

```bash
DEFAULT_WORKSPACE="$HOME/projects"   # default: the current directory
TERMINAL_CMD=auto          # or xfce4-terminal / alacritty / kitty
SEED_EXTENSIONS=1          # copy VSCode extensions into new slots
CODE_ARGS=""               # e.g. "--disable-gpu"
```

Every setting can be overridden for one call with an env var, which wins over
the config file: `MCD_WORKSPACE`, `MCD_TERMINAL`, `MCD_SEED_EXTENSIONS`,
`MCD_CODE_ARGS`.

One-off env var: `MCD_INLINE=1` runs the AI in the current terminal instead of
opening a new window.

## Implementation notes

- `xfce4-terminal` is launched with `--disable-server`. Without it the command
  is executed by the pre-existing terminal daemon, whose `HOME` is still the
  real one — the isolation would silently leak.
- Each slot writes an `env.sh` plus a `run-<ai>.sh`; the terminal only has to
  execute a single file, which avoids layers of nested quoting.
- Electron (VSCode/VSCodium) overwrites its own `environ` area, so
  `multiconfigdir ps` also matches the slot path in `cmdline` as a fallback.
- `remove` is safe: a slot only contains symlinks, and `rm -rf` does not follow
  them into the real HOME.
- Sourcing the script only accepts `install`, and it uses `return` rather than
  `exit`, so it can never close your shell.

## Use at your own risk

`multiconfigdir` is a plain shell script, provided as is, without warranty. You
are responsible for how you use it and for your own data:

- `remove` permanently deletes a slot, including its sessions, history and
  credentials. There is no undo.
- `stop` and `stop-all` end every process in a slot, and any unsaved work in
  those processes is lost.
- Slots are symlinks into your real HOME. Shared files changed inside a slot
  change in your real HOME too.

Keep backups of anything you cannot afford to lose, and read the script
before you run it.

## License

MIT. See [LICENSE](LICENSE).
