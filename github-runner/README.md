# GitHub Actions runner host

The `github-runner` component turns an Ubuntu 24.04 VM into a host for GitHub Actions self-hosted runners. Jobs on
self-hosted runners don't use a private repository's Actions minutes. The hardening, alerts, audit, weekly update
and `hostctl` come from the shared [host tools](../host/README.md); this folder adds the runners and `ghrunner`.

| File | What it is |
| --- | --- |
| `runner-lib.sh` | The runner component: download, SHA-256 check, register, resize, unregister, doctor checks, hooks |
| `ghrunner.sh` | The runner command, installed as `/usr/local/bin/ghrunner` |
| `setup-runner.sh` | Runs the host setup for this component; `status` and `remove` |
| `install.sh` | Kept so the old one-line install URL still works; runs `host/install.sh github-runner` |
| `tests/ghrunner-test.sh` | Tests the host tools' and the runner's parsing and decisions against sample input |
| `tests/version-check.sh` | CI check: a change to the scripts raises the version and adds a changelog line |

## What it adds to the host

| Step | Result |
| --- | --- |
| Runners | Latest release, SHA-256 checked, one systemd service each, as the `runner` user (which can't log in over SSH) |
| Restarts | A runner that crashes restarts by itself after 30 seconds. If it fails 4 times in 15 minutes, systemd stops trying and you get an alert (see When a runner stops) |
| Sizing | Runners and labels to fit the machine (see Sizing) |
| Tool locations | Each runner's `.env` tells setup actions where to install tools (see below). Existing runners get it too |
| Clean-up | CI leaves volumes behind, so this host's weekly clean-up removes unused volumes too |
| Weekly update | Waits until no job is running and pauses the runners while packages are upgraded |
| `ghrunner` | `/usr/local/bin/ghrunner` |

## Sizing

Each runner gets at least 5 GB of memory and 3 cores, and there is always at least one per repository. The first
runner gets the `<repo>-stack` label from 6 GB, and machines under 10 GB get swap.

| Machine (OVH) | Cores, memory | Runners per repository | `<repo>-stack` label | Swap |
| --- | --- | --- | --- | --- |
| VPS-1 | 2, 4 GB | 1 | No: the GroundCore stack job stays on GitHub's runners | 4 GB |
| VPS-2 | 4, 8 GB | 1 | Yes | 4 GB |
| VPS-3 | 6, 12 GB | 2 | Yes, on the first | None |
| VPS-4 | 8, 24 GB | 2 (cores are the limit) | Yes, on the first | None |

Override with `RUNNER_COUNT`, `STACK_LABEL=yes|no` and `SWAP_SIZE_GB`.

## Resizing the VM

After changing the VM's size, run `sudo --preserve-env=GITHUB_TOKEN ghrunner resize`. `hostctl doctor` warns when
the runners no longer match the machine. For every repository with runners here, `resize`:

1. Adds runners the machine now fits.
2. Gives runner 1 the `<repo>-stack` label, or takes it away, by registering it again in its own folder.
3. Removes runners above the count, highest number first.

Whatever it can't do, it lists under "Still to do" with the reason and how to finish, then exits 1:

| Reason | How to finish |
| --- | --- |
| The runner is running a job (removing or relabelling it would cancel the job) | Run `resize` again once `ghrunner status` shows it idle |
| No token: no `GITHUB_TOKEN` and no terminal to paste one into | Run it with `GITHUB_TOKEN` set, or from a terminal |
| GitHub refused to unregister it | The exact commands to remove it by hand, once it's gone from Settings > Actions > Runners |
| Its labels are unknown (registered before ghrunner recorded them in the runner's `.labels` file) | Run it with `GITHUB_TOKEN` set, so ghrunner reads them from GitHub |

`resize` applies the sizing rule to every repository, including one given a different count with
`ghrunner add <repo> <count>`. To keep a different count, set `RUNNER_COUNT` when running it. Running
`setup-runner.sh` again does the same as `resize`, for `RUNNER_REPOS` and every repository already on the machine.

## Repository or organization runners

Runners serve a **target**: one repository, or a GitHub organization.

| | Repository runners | Organization runners |
| --- | --- | --- |
| Serve | One repository | Every private repository in the organization, whichever has jobs waiting |
| Where your repositories live | Your personal account, or an organization | An organization (a free one is fine) |
| `ghrunner` target | `GroundCore` or `owner/repo` | `--org <org>` |
| Labels | `<repo>-ci`, `<repo>-stack` | `<org>-ci`, `<org>-stack` |
| Token (fine-grained) | Resource owner: you. Repository permission **Administration: Read and write** | Resource owner: the organization. Organization permission **Self-hosted runners: Read and write** |
| Several repositories on one VM | Each gets its own runners (sized separately, so the VM can be oversubscribed) | They share the runners |

Pick organization runners when more than one repository builds on this VM. A personal account can't share
runners between its repositories; that's GitHub's rule, not this tool's. To move from repository runners to an
organization, see [Moving to organization runners](#moving-to-organization-runners).

### Private repositories

A public repository on a self-hosted runner would let anyone's pull request run as root on this VM, so `ghrunner`
refuses:

| Target | Refused when | `hostctl doctor` |
| --- | --- | --- |
| Repository | It's public | FAIL |
| Organization | It has public repositories, unless `GITHUB_TOKEN` shows its **Default** runner group doesn't allow public repositories (GitHub's default) | FAIL; run `add` or `resize` with `GITHUB_TOKEN` set to confirm the group's setting |

## Run it

1. Create the VM (Ubuntu 24.04, with your SSH key). Use it for nothing else you'd mind CI code reaching: runners
   run whatever is pushed to a branch, with Docker and sudo, which are root.
2. Have a GitHub token ready, or plan to paste tokens as you go:
   1. **A token (recommended).** On GitHub: Settings > Developer settings > Fine-grained tokens, with a 7-day
      expiry. Delete it when you're done.

      | Target | Resource owner | Repository access | Permission |
      | --- | --- | --- | --- |
      | Repositories | You | Only the repositories the runners serve | Repository: Administration: Read and write |
      | Organization | The organization | (none needed) | Organization: Self-hosted runners: Read and write |
   2. **Paste as you go.** Press Enter when asked for a token. For each runner, setup asks for a registration token
      from the repository's or organization's Settings > Actions > Runners > New runner page. Each lasts an hour.
3. Log in to the VM as your admin user and run:

   ```sh
   curl -fsSL https://raw.githubusercontent.com/Sna-ke/utilities/main/host/install.sh | sudo bash -s -- github-runner
   ```

   It asks for the token, then the host questions (SSH port, Pushover; see the [host tools](../host/README.md#install)).
   With no `RUNNER_REPOS`, a new VM serves GroundCore. To choose:

   | Serve | Run with |
   | --- | --- |
   | An organization | `curl ... \| sudo RUNNER_REPOS=org:example-org bash -s -- github-runner` |
   | Several repositories | `curl ... \| sudo RUNNER_REPOS=GroundCore,mealplan bash -s -- github-runner` |

   `RUNNER_REPOS` only adds. Running setup again (`doctor --fix`, `self-update`) keeps what's on the VM and never
   brings back a target you deleted.
4. If setup says a reboot is needed, run `sudo reboot`. The runners come back by themselves.
5. In each repository, set the Actions variables its CI reads (repository variables: on GitHub Free, private
   repositories can't read organization variables). For GroundCore, see its `deploy/ci-runner.md`:

   | Variable | Repository runners | Organization runners |
   | --- | --- | --- |
   | `CI_RUNNER` | `<repo>-ci` | `<org>-ci` |
   | `CI_STACK_RUNNER` | `<repo>-stack` | `<org>-stack` |
6. Check the host with `hostctl doctor` and the runners with `ghrunner status`.

## `ghrunner`

| Command | What it does | sudo |
| --- | --- | --- |
| `ghrunner add <repo> [count]` <br> `ghrunner add --org <org> [count]` | Registers runners 1 to `count` for a repository or an organization, with the usual folders, names and labels. `count` defaults to the Sizing rule above. Runners that exist are kept | Yes |
| `ghrunner delete <repo>` <br> `ghrunner delete --org <org>` | Stops, uninstalls and unregisters that target's runners, then deletes their folders | Yes |
| `ghrunner resize [<repo> \| --org <org>]` | After a VM resize: adds, relabels and removes runners to match the Sizing rule. Lists anything it couldn't do, with why and how, and exits 1 (see Resizing the VM) | Yes |
| `ghrunner restart [runner...]` | No names: starts every runner that isn't running. With names (as `status` shows them): restarts those, skipping any in the middle of a job. Then shows the status | Yes |
| `ghrunner status` | Each runner: service state, idle or busy, and the job it is running | No |
| `ghrunner stats [days]` | From the journal, for the last 7 days or `days`: jobs started and completed, results and average time, per runner and per repository. Then disk use of `/` and Docker, memory, swap, the last clean-up and the last reboot | No |
| `ghrunner help` | Lists the commands | No |

`ghrunner doctor`, `audit`, `update`, `prune`, `version` and `self-update` still work: they run `hostctl`'s, which
cover the whole host (see the [host tools](../host/README.md#hostctl)).

`<repo>` is a repository name (owner `GITHUB_OWNER`, default `Sna-ke`) or `owner/repo`. `add`, `delete` and
`resize` get tokens from `GITHUB_TOKEN`, or ask you to paste one. For example:

```sh
sudo --preserve-env=GITHUB_TOKEN ghrunner add --org example-org
sudo --preserve-env=GITHUB_TOKEN ghrunner add example-org/example-app 2
sudo ghrunner delete example-app
ghrunner stats 30
```

Without sudo, the read-only commands show what an ordinary user can see. Job names and runner versions come from
the journal, which needs sudo or membership of the `adm` group (Ubuntu's default admin user has it).

### The runner's `doctor` checks

`hostctl doctor` adds these rows on a runner host:

| Check | Passes when | `--fix` fixes it |
| --- | --- | --- |
| Runner services | All active | Yes (starts them; or `sudo ghrunner restart`) |
| Runner restarts | Every runner service restarts by itself after a crash | Yes |
| Sizing | Runners and labels fit the machine | Yes (runs `resize`) |
| Private repositories | No public repository can use the runners (see Private repositories) | No: `sudo ghrunner delete <target>`, or fix the organization's Default runner group |
| Tool locations | The tool cache exists, and every runner's `.env` is set | Yes |

## When a runner stops

`ghrunner status` shows it as `failed` / `stopped`, and GitHub shows it offline: jobs wait for the other runners.

| What happened | What you see | What to do |
| --- | --- | --- |
| It crashed once (out of memory during a big build, a network blip) | Nothing: it's back within 30 seconds | Nothing |
| It keeps crashing (4 times in 15 minutes) | A Pushover alert "service stopped", and a notice at your next SSH login | 1. See why: `sudo journalctl -u 'actions.runner.*<runner name>.service' -n 60 --no-pager` <br> 2. Fix the cause (below), then `sudo ghrunner restart` |
| Someone stopped it | `inactive` in `status` | `sudo ghrunner restart` |

| The journal says | Cause | Fix |
| --- | --- | --- |
| `status=9/KILL`, or `oom-kill` in `sudo journalctl -k` | Out of memory | `sudo ghrunner resize`; if it still fits on paper, fewer runners: `sudo ghrunner delete` and `add` with a smaller count |
| "registration has been deleted", "runner has been removed" | GitHub dropped it (offline about 14 days, or removed in Settings) | `sudo ghrunner delete <repo>`, then `sudo ghrunner add <repo>` |
| Anything else | | `sudo ghrunner restart`; if it fails again, `sudo reboot` (runners start with the VM) |

## Other commands

| Command | Does |
| --- | --- |
| `sudo bash /usr/local/lib/hostctl/github-runner/setup-runner.sh status` | Same as `ghrunner status` |
| `sudo bash /usr/local/lib/hostctl/github-runner/setup-runner.sh remove` | Unregisters every runner on this VM. Run it before deleting the VM, or GitHub keeps them listed as offline for 14 days |

## Moving to organization runners

For moving repositories from your personal account into an organization so they share runners. CI keeps working
on GitHub's runners while you do this (step 3 removes the variables that point at the runners).

1. **Update the VM first:** `sudo hostctl self-update`. Organization runners need version 2.4.0 or later.
2. **Create the organization:** github.com > your picture > Your organizations > New organization > Free.
3. **Point CI at GitHub's runners for now.** In each repository with runners: Settings > Secrets and variables >
   Actions > Variables: delete `CI_RUNNER` and `CI_STACK_RUNNER`.
4. **Remove the repository runners, before moving the repositories** (afterwards, GitHub's API can't reach them at
   the old address). On the VM, once `ghrunner status` shows them idle, for each repository:
   `sudo ghrunner delete GroundCore`.
5. **Move each repository:** its Settings > General > Danger Zone > Transfer > the organization. Secrets, deploy
   keys and webhooks move with it; GitHub redirects the old address.
6. **Check the organization's runner group:** the organization's Settings > Actions > Runner groups > Default.
   Repository access: all repositories; public repositories: not allowed (both are GitHub's defaults).
7. **Make a token:** Settings > Developer settings > Fine-grained tokens > Generate. Resource owner: the
   organization. Organization permissions: Self-hosted runners: Read and write. Expiry: 7 days. If the
   organization isn't offered as resource owner, allow fine-grained tokens in the organization's Settings >
   Personal access tokens.
8. **Add the organization's runners** on the VM:

   ```sh
   read -rsp "Token: " GITHUB_TOKEN && export GITHUB_TOKEN
   sudo --preserve-env=GITHUB_TOKEN ghrunner add --org example-org
   ```
9. **Point CI back at the runners.** In each repository, add the variables again, now with the organization's
   labels: `CI_RUNNER` = `example-org-ci`, `CI_STACK_RUNNER` = `example-org-stack`.
10. **Update your clones:** `git remote set-url origin git@github.com:example-org/<repo>.git`.
11. **Check:** push a commit; the run's log shows "Runner name: <host>-example-org-…". Then `sudo hostctl doctor`.

## Moving to a new VM

1. Run the one-line install on the new VM.
2. Run `remove` on the old one.
3. Delete the old VM.

Runner names include the VM's hostname, so old and new never clash.

## Where jobs install tools

Setup actions are written for GitHub's own runners, where system folders are writable. On this host they run as
the `runner` user, so each runner's `.env` file (read by the runner when it starts, passed to every job) points
them somewhere writable. Workflows need no changes.

| Setting | Value | Why |
| --- | --- | --- |
| `DOTNET_INSTALL_DIR` | `/home/runner/<runner>/.dotnet` | `actions/setup-dotnet` installs to `/usr/share/dotnet` by default. One folder per runner, so two jobs never install into the same one |
| `AGENT_TOOLSDIRECTORY`, `RUNNER_TOOL_CACHE` | `/opt/hostedtoolcache`, owned by `runner` | GitHub's prebuilt Python (`setup-python`) and Ruby (`setup-ruby`) only work from this path. Shared by all runners; `setup-node`, `setup-java` and `setup-go` use it too |

`setup-runner.sh` and `ghrunner add` apply these to every runner and restart the ones whose settings changed. A
runner in the middle of a job is left alone, with the command to restart it afterwards. `hostctl doctor` reports
any runner without them.

| Other setup actions | On this host |
| --- | --- |
| `shivammathur/setup-php` | Installs PHP system-wide with apt and sudo, which the `runner` user has. Two jobs wanting different PHP versions at the same time would clash |
| Anything else | If a job fails with "Permission denied", look in the action's README for an install-folder setting, and add it to `runner_env_settings` in `runner-lib.sh` |

## Testing

`tests/ghrunner-test.sh` checks unit names, cgroups, `.runner` files, runner output, journal JSON, job statistics,
resize decisions, `.env` settings and tables against sample input, alongside the host tools' checks. It runs in CI
and anywhere with `bash github-runner/tests/ghrunner-test.sh`.

Only a real runner host can test registering, re-registering and unregistering with GitHub, the unit names the
runner's `svc.sh` writes, `Runner.Worker` cgroups, and the runner's real journal output.
