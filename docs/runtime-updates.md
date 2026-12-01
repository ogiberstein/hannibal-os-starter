# Updating Hermes with a cheap rollback

On a laptop, use the official `hermes update`. Recent releases stop the gateway during the update, check the new code compiles, and roll the checkout back if it does not. That is enough for most people.

On an always-on server, the gateway is how you reach every agent. If an update breaks it, you lose the chat you would use to fix it. The pattern below keeps the old version installed next to the new one, so getting back is one command and one restart.

## The pattern

- Each Hermes release lives in its own folder with its own virtual environment: `/opt/hermes-runtimes/<tag>/hermes-agent`.
- One symlink (`/usr/local/lib/hermes-agent`) points at the live release. Your `hermes` launcher and the gateway service use the symlink.
- `/opt/hermes-runtimes/previous` points at the release you switched away from.
- No private patches. You run exact upstream releases, so every update is a clean swap.

`scripts/hermes-runtime.sh` implements this in about 100 lines. Install it once:

```bash
sudo install -m 0755 scripts/hermes-runtime.sh /usr/local/sbin/hermes-runtime
```

Then read the variables at the top and set the ones that differ on your host (`HERMES_RUNTIME_ROOT`, `HERMES_LIVE_LINK`, `HERMES_RESTART_CMD`, `HERMES_HEALTH_CMD`, `HERMES_EXTRAS`). The `all` extra does not include chat adapters (checked in v0.22.5 and v0.23.5), so keep one extra per chat platform you use in `HERMES_EXTRAS`: `slack`, `telegram` or `discord`.

## One-time setup

The official installer puts Hermes in one folder, and your launcher and gateway service point straight at it. The script needs them to go through the live symlink instead. It refuses to switch until that symlink exists.

1. Install the release you run today side by side: `hermes-runtime install v0.22.5` (use your current tag).
2. Create the live symlink: `sudo ln -s /opt/hermes-runtimes/v0.22.5/hermes-agent /usr/local/lib/hermes-agent`.
3. Make the `hermes` on your PATH a two-line wrapper that runs the live release:

   ```bash
   #!/usr/bin/env bash
   exec /usr/local/lib/hermes-agent/venv/bin/python /usr/local/lib/hermes-agent/hermes "$@"
   ```

4. Reinstall the gateway service from that wrapper (`sudo hermes gateway install --system`), restart it, and send one real message to check it answers.

The defaults assume a system-wide service named `hermes-gateway.service`. If you run a user service, set `HERMES_RESTART_CMD` and `HERMES_HEALTH_CMD` to the matching Hermes restart command and a `systemctl --user is-active` check. `install` needs `uv` on the PATH. Under `sudo` it often is not (uv usually lives in `~/.local/bin`), so pass the full PATH or run as the user that owns the runtime folder.

## Use it

```bash
hermes-runtime install v0.22.5     # side-by-side install; nothing live changes
hermes-runtime switch v0.22.5 --dry-run
hermes-runtime switch v0.22.5      # flip the symlink, restart, wait for health
hermes-runtime rollback --dry-run
hermes-runtime rollback            # back to the previous release
hermes-runtime status
```

After a switch, send one real message to the bot and check the reply arrives. A healthy service is not the same as a working chat.

If you decline the restart prompt, nothing restarts and the script puts both links back. If the restart itself fails, the script also puts the links back, but the gateway may be stopped: check `systemctl status hermes-gateway.service` before you retry.

## Before you switch

- **Run it from an SSH shell.** Never ask an agent to restart the gateway it is answering through.
- **Switch when the agents are idle.** From v0.22.3, `hermes gateway restart` lists live sessions and asks before it interrupts them. With no terminal it refuses unless you pass `--yes`. From v0.23.2, if work is still running when the restart's wait runs out, the old process stays up and restarts itself on the new code once idle. The service looks healthy while it still runs the old code, so check that its main PID changed (`systemctl show -p MainPID hermes-gateway.service`).
- **Read the release notes.** Look for config migrations. A new release may rewrite settings in every profile's `config.yaml` on first start. If you want to keep your current values, back up each profile's `config.yaml` first and diff it after the switch.
- **Back up the session database once** before a major version. Newer releases may migrate it on first start. Check the notes for whether the previous release can still read it.
- **Restart anything else that runs Hermes code** (desktop backends, long-running CLI sessions). They keep old code in memory.
- **Check your MCP tools after every restart.** Ask the agent to list them, or check the gateway log. On v0.22.x a missing MCP dependency is logged only at debug level, so a gateway can come back healthy with no MCP tools.
- **Experiment in a separate runtime copy, not only a separate `HERMES_HOME`.** On v0.22.2 a `hermes` command run under a scratch home can still write dependency state for the shared install. The next gateway restart may then load a reduced environment, for example without MCP ([upstream issue #143259](https://github.com/NousResearch/hermes-agent/issues/143259), still open on 1 December 2026). Use `hermes-runtime install` into a scratch `HERMES_RUNTIME_ROOT` for plugin or config experiments. Give any scratch `HERMES_HOME` its own new folder (for example from `mktemp -d`), never `/tmp` itself or another shared folder: Hermes makes its home owner-only (`0700`), and a `/tmp` at `0700` breaks package updates.
- **Keep one previous release.** Delete older folders by hand once the new one has run for a few days.

## What the install step does

1. Shallow-clones the tag from upstream and disables pushes from that clone.
2. Runs `uv sync --locked` into the release's own `venv`, using the tag's own `.python-version`.
3. Writes an install stamp marking the checkout as externally managed, when the release supports it. Without the stamp, newer releases treat a source checkout as self-updating and build a separate environment on first launch.
4. Smoke-tests `hermes --version` and the gateway import.

## Verification status

The switch, rollback, dry-run, refusal and failed-health paths are covered by `tests/test_hermes_runtime.py` with stand-in runtimes. The install path mirrors a script used on a real server for several upstream releases, but this public copy has not run an install end to end. Try `install` on a scratch `HERMES_RUNTIME_ROOT` before you rely on it.
