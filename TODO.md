# TODO

Open follow-ups for this Orca WSL setup. See [ORCA-WSL-SETUP.md](ORCA-WSL-SETUP.md) for details.

## From the Nov 28, 2026 WSL restarts

- [ ] Confirm the Windows client reconnects to the WSL runtime now that both are on `1.4.281`.
- [ ] Confirm Orca Mobile opens the WSL workspace with `1.4.281`.
- [ ] If WSL crashes again, run `journalctl -b -1 -k --no-pager | tail -40` right after it comes back, and record how the previous boot ended. The root cause is still unknown.
- [ ] Run `wsl --update` from PowerShell to move off WSL `2.1.5.0`, then record the new `wsl --version`.
- [ ] Once the clients have reconnected and WSL is stable, remove `~/.local/opt/orca-app/squashfs-root.previous` (the `1.4.240` rollback copy).
