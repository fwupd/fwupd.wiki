The issue requires more information from somebody that can reproduce the issue. Upstream developers are unable to begin fixing this until more information is provided.

* **Describe the bug**: A clear and concise description of what the bug is.
* **Steps to Reproduce**: Steps to reproduce the behavior.
* **Expected behavior**: A clear and concise description of what you expected to happen.
* **fwupd version information**: Please provide the version of the daemon and client.

```shell
fwupdtool get-report-metadata
fwupdtool hwids
```
* How you installed fwupd (`apt`, `dnf`, `pacman`, source, etc)
* The output of the fwupd devices recognized in your system:

```shell
fwupdmgr get-devices --show-all-devices
```

* Operating system and version:
* Have you tried rebooting?
* Is this a regression?

Additionally, a daemon verbose log may be requested, which can be captured using `sudo /usr/libexec/fwupd/fwupd -vv &> log.txt` and then after a few seconds the daemon can be stopped with `ctrl+c" and the log can be **attached** to the issue.