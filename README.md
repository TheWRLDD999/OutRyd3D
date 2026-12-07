# Lucid Music

A responsive fan-made music companion concept for iPhone, iPad and Mac. It can show live Spotify playback and artwork after Spotify app credentials are configured. YouTube Music search uses the official YouTube Data API and shows an unmodified video thumbnail; it cannot read the song currently playing in YouTube Music.

## Run it

Host this folder on an HTTPS website. Spotify sign-in and the installable web-app features require a secure web address; opening `index.html` directly as a file is only for viewing the sample screen.

## Connect Spotify

1. Create a Spotify app in the Spotify Developer Dashboard and copy its Client ID. A client secret is not used in this browser app.
2. Add the full HTTPS address of `index.html` to the app's Redirect URIs. The address must match exactly.
3. Open Lucid at that address, enter the Client ID, and tap **Connect**. Approve the read-only current-playback permissions in Spotify.

Spotify currently requires the developer account to have Premium for Development Mode apps. A Development Mode app can have up to five approved users; other users must be added to its allowlist.

Lucid uses Spotify Authorization Code with PKCE. Its client ID and sign-in tokens are stored in this browser's local storage. Use **Disconnect** inside Lucid to clear its saved Spotify session.

## Search YouTube Music

1. In Google Cloud Console, create a project and enable YouTube Data API v3.
2. Create an API key, enter it in Lucid, and search for an artist or song.

The search result opens in YouTube Music. Google’s public YouTube API does not expose YouTube Music's current playback state or provide album artwork as music metadata; the result image is the video's thumbnail.

## Add to your Apple devices

- **Mac:** Open the hosted page in Safari and choose **File → Add to Dock**.
- **iPad:** Open the hosted page in Safari, tap **Share → Add to Home Screen**.

This installs the responsive web app. A true desktop or Home Screen widget that appears in Apple's widget gallery needs a native app and a separate WidgetKit extension.

## Privacy and artwork

Lucid has no backend. Sign-in tokens, the Spotify Client ID and the YouTube API key stay in the browser's local storage on the device. Artwork and metadata come directly from Spotify or YouTube. Lucid is an independent fan concept and is not affiliated with Apple, Juice WRLD, Spotify or YouTube.
