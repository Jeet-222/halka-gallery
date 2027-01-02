# Privacy

Halka Gallery has no account, no ads and no tracking. It never uploads your photos, videos or music.

**When it uses the internet**

- **Map.** Opening the map downloads map pictures from OpenStreetMap. Their server sees your internet address and which area of the map is on screen, as with any website.
- **Updates.** At most once a day, and whenever you open Updates, the app asks GitHub about the newest version. If you tap Update now, it downloads that version from GitHub. It sends nothing about you or your photos, though GitHub sees your internet address, as with any website. To turn off the daily check, go to Settings → Check for updates → Tell me about updates.

**What stays on the phone**

- Words read from photos, and the places photos were taken. Both are left out of Android's backup.
- Photos in Private. They are stored inside the app's own space, which other apps cannot open. They are not encrypted separately there.
- Your PIN, pattern or password for Private, from version 3.1. Halka keeps only a salted, one-way fingerprint of it (PBKDF2), never the code itself, and leaves it out of Android's backup. It is a lock on the app, not encryption.

- Your music lists: hearts, playlists, the queue, and how often you play each song. They are never sent anywhere.

**Private backup (off until you turn it on)**

From version 2.8, the app can keep a copy of your Private photos and videos in `Documents/Halka Private` on your phone. Each file is encrypted with AES-256 under a key that only your password unlocks. File names, dates, albums and notes are encrypted too. Others could still see how many files there are and roughly how big they are.

The app never uploads this folder and never sends your password. If you forget the password, the backup cannot be opened by anyone. If you use another app that syncs your Documents folder, that app may copy the encrypted files.

**Home screen widgets**

Widgets show your photos on the home screen, where anyone holding the phone can see them. They never show Private photos, hidden albums, or albums you left out of Library. They are drawn on the phone and send nothing anywhere.

From version 4.0, Halka keeps small, finished pictures for its widgets in its own storage, and only lets your home screen app read them. They are deleted when you remove the widget, and are left out of Android's backup. The Music widget, the notification and the lock screen show the song that is playing.

**What Android may back up**

If your phone's own backup is on, Android can save the app's settings, your music lists and the notes you write on photos to your Google account.

**Permissions**

| Permission | Why |
|---|---|
| Photos and videos | To show them |
| Music and audio | To find and play your songs. Asked only when you open the Music tab |
| Run in the foreground, keep awake, audio settings | To keep the music playing while the app is closed, and for the equaliser |
| Location inside photos | To place them on the map and in details |
| Manage media | Optional: fewer pop-ups when you delete or move |
| Fingerprint or screen lock | To open Private and hidden albums |
| Wallpaper | To set a photo as wallpaper |
| Internet | Map, update check and update download only |
| Install unknown apps | Optional: to install Halka's own updates from inside the app |
