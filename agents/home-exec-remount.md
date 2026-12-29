# Tor Browser and a noexec home

- Tor Browser runs from the home folder (`~/.tb`). `remount-secure` level 3 (the
  default) mounts `/home` `noexec`, so Tor Browser does not start.
- `torbrowser` `check_noexec` detects this, explains how to allow exec
  (`remount-secure --set-level 2`) and exits 5. `update-torbrowser`
  `tb_home_exec_info` shows the current state.
- No automatic remount, no PAM hook, no privleap action:
  - A remount does not reach a session that already has its own mount namespace
    (`pam_namespace`): https://www.kicksecure.com/wiki/Dev/remount-secure
  - Any process of the user could trigger it, so it protects little more than
    level 2.
  - An exception for only the Tor Browser folder is open to symlink races in the
    user-writable home, and malware could use that folder too.
- Exception: Qubes disposables. `tb-updater-dispvm.service` binds the browser
  folder into the home at boot, before the user session, and mounts it exec.
