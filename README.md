# YouTube Watch Later Homepage

A browser extension that replaces the YouTube homepage feed with your Watch Later playlist. Open youtube.com and instead of recommendations you get a grid of the videos you saved, without being redirected to the playlist page.

## How it works

- A content script runs on `https://www.youtube.com/*`. When you are on the homepage (`/`), it clears YouTube's recommendation grid and mounts a React component in its place. It re-mounts after YouTube's in-app navigation (`yt-navigate-finish`).
- The videos come from fetching `https://www.youtube.com/playlist?list=WL` with your existing YouTube session and reading the `ytInitialData` JSON embedded in that page. Nothing is sent anywhere else and no API key of your own is needed.
- Clicking a video opens it inside the Watch Later playlist context.
- Sort buttons: **Newest** (default), **Oldest**, or **Randomize**.
- Styled to match YouTube's dark theme.

Only the first page of the playlist that YouTube embeds in the HTML is shown, so very long Watch Later lists may be cut off.

## Known issue

Each card has a remove button meant to take the video out of Watch Later through YouTube's internal `edit_playlist` endpoint. It does not work yet (last commit: "tried fixing watch later remove button but failed").

## Tech stack

[WXT](https://wxt.dev/) (Manifest V3), React 19, TypeScript. Permissions: `storage` and host access to `www.youtube.com`.

## Development

```bash
npm install          # also runs `wxt prepare`
npm run dev          # opens Chrome with the extension loaded
npm run dev:firefox  # same for Firefox
```

## Build and install

```bash
npm run build        # output in .output/chrome-mv3
npm run zip          # zipped build for sharing
```

Load `.output/chrome-mv3` as an unpacked extension from `chrome://extensions` (Developer mode on). `npm run build:firefox` and `npm run zip:firefox` produce the Firefox build.

The popup (`entrypoints/popup`) is still the WXT starter page and does nothing useful.

Status: works for viewing and sorting, remove button broken. Last changed November 2025.
