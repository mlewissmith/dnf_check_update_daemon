# dnf_check_update_daemon

- Maintain up-to-date human readable list of available package updates.
- Notify users of available packages updates

This project leverages **inotify(7)** to monitor the **dnf** package cache
`/var/cache/dnf/packages.db`; whenever the cache changes due to package
installation or newly-available updates, a human-readable text file is written
containing a list of the available updates.

The location of the text file is available at `$DNF_CHECK_UPDATE_DAEMON_TXT`

## Runtime requirements

- `/usr/bin/inotifywait` from **inotify-tools**
- **python3-pystray**
- **python3-inotify**
- **zenity**

## Compilation

The **meson(1)** build system is used to ensure the various pieces know where
each other live...

```
meson setup BUILDDIR [ -Doption=value ... ]
meson install -C BUILDDIR
```
### Common build options

| option        | default                                | description  |
| ------------- | -------------------------------------- | -----------  |
| `packages_db` | `/var/cache/dnf/packages.db`           | Location of *dnf* package cache database.  We monitor this. |
| `updates_txt` | `/var/run/dnf_check_update_daemon.txt` | Location of human-readable text file.  We write this. |

For detailed build options, inspect `meson.options` and the `meson.build` files

## The pieces...

- system daemon `{prefix}/libexec/dnf_check_update_daemon/daemon.sh`
  + systemd unit `{systemd_unitdir}/dnf_check_update_daemon.service`
  + bash profile.d `{prefix}/profile.d/dnf_check_update_daemon.sh` exporting `$DNF_CHECK_UPDATE_DAEMON_TXT`
- userspace tool `{prefix}/bin/dcud.sh`
  + application menu
  + systray icon `{prefix}/libexec/dnf_check_update_daemon/user_pystray.py`
  + user notifications `{prefix}/libexec/dnf_check_update_daemon/user_notifyd.sh`
