# Privacy policy: genlm-uploader

Last updated: 29 November 2026

genlm-uploader is a private tool used only by the owner of the "Generative Language Models" YouTube channel
(https://www.youtube.com/channel/UCYOKW2nbzRJuBEwWrxP7xMQ). **It uses YouTube API Services.** By using it, the
channel owner is bound by the YouTube Terms of Service (https://www.youtube.com/t/terms), and Google's handling of
data is described in the Google Privacy Policy (https://policies.google.com/privacy).

## What it accesses and why

With the channel owner's permission (Google sign-in, scope `youtube`), it calls the YouTube Data API to:
upload the course's own videos (`videos.insert`), set their titles, descriptions and tags (`videos.update`), set
their thumbnails (`thumbnails.set`), and create playlists and add the videos to them (`playlists.insert`,
`playlistItems.list`, `playlistItems.insert`); `channels.list` confirms which channel it is signed in to.

## What it stores, shares and collects

- It stores only the owner's sign-in token, on the owner's own computer, and the ids of the uploaded videos and
  playlists, in the course's own files.
- It does not collect, store or share data about viewers or any other person or channel.
- It shares nothing with third parties. It uses no cookies or tracking.

## Removing access and data

Access can be revoked at any time at https://myaccount.google.com/permissions (Google security settings). Deleting
the local token file removes all stored authorisation data; nothing else is kept.

Contact: open an issue in this repository.
