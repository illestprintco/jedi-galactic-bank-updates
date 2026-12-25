# Jedi Galactic Bank v0.10.0 for Windows x64

Close the bank server and copy the entire existing folder to private storage. Download JediGalacticBank-0.10.0.exe from the public v0.10.0 GitHub release. Run setup as your normal Windows user. At the directory page choose the folder **containing bank.sqlite3** for an upgrade. For a new installation use the default folder. Launch the new desktop shortcut and check the version, balance, history and parent cards before retiring the old shortcut. Setup saves a verified SQLite copy under backups and tests a disposable copy with the new runtime before switching the shortcut. Previous app files remain available.

For future updates use Parent → Updates. Keep the install location unchanged. The updater verifies the public release installer against the size and SHA-256 in the latest release version.json. This first upgrade from v0.9.9 requires a manual download.

Under Parent → Account leave a field blank to keep it unchanged. Set to zero clears a balance. XP changes recalculate progression. Reading counts and historical savings achievements remain based on history.

To transfer, use Parent → Updates → Download backup. Keep this unencrypted file private. On the destination install the same version, create a temporary PIN if prompted, then use Parent → Updates → Restore a trusted backup. Restore replaces the database including the destination PIN and registered cards. Use the original PIN afterward. Temporary reading approvals expire. Browser preferences such as music volume and selected saber stay with the browser. Restore only your own trusted backups. Safety copies are in the install folder under backups.

For recovery close all bank servers. Launch the previous shortcut if needed. If the database also needs recovery, keep a copy of the current folder and restore a verified safety copy as bank.sqlite3 while all servers are stopped.
