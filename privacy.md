---
title: Privacy policy
---

# Tower Photo Backup privacy policy

Effective December 13, 2026

Tower Photo Backup is a personal backup tool operated by [eng-aguilera](https://github.com/eng-aguilera) for the owner's own Google account.

## Data access and use

The app reads selected local photos, videos and their associated metadata to copy them to Google Drive. Google OAuth lets the owner authorize access without giving the app a Google password. With the `drive.file` permission, the app can manage files it creates and files explicitly opened or shared with it. It uses file names, folder paths, file identifiers, sizes, timestamps and available checksums to locate backups, compare files and verify transfers.

## Storage and sharing

The private backup server stores authorization tokens, backup settings and transfer history. Logs may contain file names, paths and error details. Access to the dashboard requires authentication over a private network. Google Drive stores the backup files under the owner's account.

The operator does not sell Google user data, use it for advertising or AI training, or share it with other parties for their own purposes. The app transfers data to Google Drive to provide the backup requested by the owner. Its use and transfer of Google API data follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Retention and deletion

Backups remain in Drive until the owner removes them or a later copy replaces them. The owner can stop scheduled jobs, remove the connection and its stored authorization from the private server, and revoke access in [Google Account connections](https://myaccount.google.com/connections). Revoking access leaves existing backups in Drive. To permanently remove those copies, delete them in Drive and empty the relevant items from the trash. Local job records and logs are retained until removed by the owner.

## This website

GitHub Pages hosts these public information pages. The site does not collect photos or Google credentials and has no analytics scripts. GitHub may process technical request data under its [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

[Return to Tower Photo Backup](https://eng-aguilera.github.io/tower-photo-backup/)
