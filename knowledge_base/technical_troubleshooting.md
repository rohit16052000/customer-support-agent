# Technical Troubleshooting

## Files not syncing
1. Check that the CloudNest desktop app shows "Up to date" or "Syncing" in the system tray, not "Paused".
2. Make sure you have not reached your storage limit (Settings > Storage).
3. Restart the desktop app. On Windows, right-click the tray icon and choose Quit, then reopen it.
4. Files larger than 50 GB, and file names containing the characters < > : " | ? * are not synced.
5. If the problem continues, sign out of the app and sign back in. This rebuilds the local sync index without deleting files.

## Slow uploads or downloads
- Upload speed depends on your internet connection. Check bandwidth limits in the desktop app under Preferences > Network; by default uploads are not limited.
- Pausing other syncing apps or VPNs often improves speed.
- Large numbers of very small files upload more slowly than a few large files.

## Mobile app issues
- Supported versions: Android 10 or later, iOS 16 or later.
- If camera uploads stop, check that the app has photo-library permission and that battery-saver mode is not restricting background activity.
- Clearing the app cache (Settings > Storage > Clear cache in the app) fixes most display problems and does not delete files.

## Restoring deleted files
Deleted files stay in the Trash for 30 days (Free plan) or 90 days (Pro and Business). Restore them from the Trash folder on the web app. Previous versions of a file can be restored from the file's "Version history" menu, within the history period of your plan.

## Shared links not working
Shared links stop working if they have expired, if the owner disabled them, or if the file was moved to Trash. Password-protected links require the password set by the owner.

## Service status
Check status.cloudnest.example for live service status and planned maintenance. Planned maintenance happens on Sundays between 2:00 and 4:00 AM IST.
