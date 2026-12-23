Slipway 1.0.3

Fixes
- Installing: progress and Cancel now match what Android is really doing. OBB game data is only copied once an install has worked, and a failed copy puts the old data back.
- Queue: files you add are staged until you start the queue. If a file changes while it waits, Slipway checks it again before installing, and only deletes it afterwards if it is unchanged.
- Bundles: trackers are now found in every split of a bundle, and in the right places. ZIPs that hold more than one app are split into separate installs.
- Report: "Same developer" only shows when the signature really matches, and a signature that can't be checked is now marked. Uninstall is only offered when it is the only thing in the way, and asks first.
- Clean-up only pre-selects files that are safe to delete.
- Folders you remove are released properly, and backups and exports no longer leave half-written files.
- Back now closes the install sheet and other pop-ups. Text contrast is better, and screens fit smaller phones and larger text.

Installs over the earlier version and keeps everything.
