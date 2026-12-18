# Updating videos and Shorts

Edit [`assets/videos.js`](https://github.com/indianbhaktidhara/indianbhaktidhara.github.io/edit/main/assets/videos.js) to add, change, or remove a card. You can edit it in GitHub without downloading the website.

New uploads do not add themselves to the homepage cards. The YouTube uploads playlist link stays current automatically; to add a card, edit this file and commit the change.

To add or edit playlist topics, use [`assets/playlists.js`](https://github.com/indianbhaktidhara/indianbhaktidhara.github.io/edit/main/assets/playlists.js). The playlist section supports topic search and group filters.

Add one entry inside `window.IBD_VIDEOS`:

```js
{ id: "YouTubeID", title: "Video title", category: "Shorts", publishedAt: "2026-12-18", description: "Short description." },
```

- Get the ID from the end of `youtu.be/VIDEOID` or after `v=` in a YouTube link.
- Use `Shorts` for a Short. Other categories are `Bhajans`, `Gita & Katha`, `Yatra`, `Live Jaap`, and `Stotram`.
- Use `Live Jaap` for a live session or replay; it appears in both Recent videos and Live sessions.
- Use the upload date as `YYYY-MM-DD`. Cards sort newest first; when two items share a date, put the one you want featured first.
- The featured video and its thumbnail update from the newest dated entry automatically.
- In GitHub, commit the edit to `main`. GitHub Pages publishes the update automatically, usually within a few minutes.

Only add videos published on the Indian Bhakti Dhara channel. A scheduled or private video may not have a public thumbnail or playback yet.
