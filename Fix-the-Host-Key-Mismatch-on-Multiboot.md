The cleanest solution is to make every OS on the machine present the exact same identity.

* Copy the SSH host keys across all OS installations. Generate or pick one set of host keys (located in `/etc/ssh/ssh_host_*` on Linux/macOS, or `C:\ProgramData\ssh\ssh_host_*` on Windows) and copy them to every other OS on the drive.
* Fix file permissions after copying. SSH will refuse to start if private host keys are readable by other users. On Linux/macOS, run:
```bash
# chmod 600 /etc/ssh/ssh_host_*_key
# chmod 644 /etc/ssh/ssh_host_*_key.pub
```
* Restart the SSH service. Run `sudo systemctl restart ssh` (or `sshd`) on each OS so it loads the unified keys.
