# Phase 0 Notes

## 1.1 Virtual Machines

- A VM shares the real CPU for normal work and pauses for the hypervisor on sensitive commands.
- It acts like it has its own RAM, disk, and network, while the host maps memory and stores the disk as a file.

## 1.2 Choose a setup

- I started with VirtualBox and moved to VMware after problems running Ubuntu.
- Before running a suspicious file in a VM, turn off the network, shared folders, shared clipboard, and drag-and-drop.
- WSL2 is lighter because it uses a small Windows-managed VM, and default Windows drive mounts and app launching make it unsafe for untrusted scripts.

## 1.6 Update the system

- Run `sudo apt update && sudo apt upgrade` so `apt` downloads fresh package lists before upgrading.
- Restart updated services, check `ls /var/run/reboot-required` for kernel reboots, and review `/var/log/apt/history.log`.

## 1.7 Take a snapshot

- A snapshot saves the VM's state at one point in time so you can roll back the disk (and memory, if the VM was running) if a test goes wrong.
- It is not a backup because it depends on the VM's base disk, usually on the same drive. A separate copy, encrypted and stored off the laptop, is needed.

## 1.8 First commands

- Run apps as a low-privilege user instead of `root`, and treat `www-data` running commands like `whoami` as a sign of command execution.
- Use process logging (`auditd` or a security agent) set up beforehand, because Cloud Audit Logs and `sudo` logs miss ordinary in-VM commands.

## Cloud security extras

- Give each GCP VM its own minimal service account instead of broad `Editor`, allow only trusted images with `constraints/compute.trustedImageProjects`, watch Cloud Audit Logs (`principalEmail` and `callerIp`), and enable Data Access logs beforehand for bucket reads.
- On a compromised VM, contain first (cut network access, remove external IP and add deny rules in GCP, and remove service account roles right away), save disk and memory evidence before stopping, investigate and rotate secrets, rebuild from a clean image, fix the entry point, then reconnect and monitor.

## 2.1 Git vs GitHub

- Git tracks changes and commit history on my laptop, so commits and local history still work when GitHub is down.
- GitHub hosts repos online for backup, sharing, and push checks, so a local commit is not a backup until pushed.

## 2.2 Account and 2FA

- Fake login pages can forward a password and TOTP code right away, so use a passkey or security key tied to the real site.
- Check GitHub's Security log for `two_factor_authentication.disabled` and `public_key.create`.

## 2.3 Foundations repo

- Keep repos private unless meant to be public, check the Security log for `repo.access` and `repo.add_member`, and use `.gitignore` only to stop untracked files from being added (it does not remove secrets already committed).
- If a key leaks, disable or delete it first, check Cloud Audit Logs (`serviceAccountKeyName`, `principalEmail`, `callerIp`) during and after the leak, delete anything created with it, then clean Git history.

## 2.4 README

- Use placeholders like `YOUR_PROJECT_ID` in READMEs, and paste copied commands into a text editor first before running anything with `sudo`.
- Protect main branches with required reviews and sign commits so GitHub marks them `Verified`.

## 2.5 Sync a local clone

- Changes made on GitHub (like adding `notes.md`) do not appear automatically in an older local clone because GitHub holds the remote copy and the laptop holds a separate copy.
- From the folder containing `foundations`, run `cd foundations`, check `git status` first (local edits or commits can stop `git pull` or cause a conflict), run `git pull` to fetch and merge, then check with `ls`.
