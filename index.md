---
title: Tower Photo Backup
---

# Tower Photo Backup

Tower Photo Backup is a personal tool that copies photos and videos from the owner's private storage to the owner's Google Drive. It uses [rclone](https://rclone.org/) to keep the original files and folder structure so the owner can open or download individual photos in Drive.

## How the backup works

The owner chooses a source folder, a destination in Drive and a schedule in a private dashboard. Each run checks for new or changed files. Deleting a local photo leaves its backup in Drive. Changing a file can replace the copy at the same path.

## Why the app requests Google Drive access

The app uses Google's `drive.file` permission to create backup folders, upload files and check existing copies. Access is limited to files the app creates or the owner explicitly opens or shares with it.

This public site provides information only. It has no sign-in form, photo gallery or access to the backup server.

[Privacy policy](https://eng-aguilera.github.io/tower-photo-backup/privacy.html) · [Terms of use](https://eng-aguilera.github.io/tower-photo-backup/terms.html)
