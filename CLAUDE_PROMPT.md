# Prompt: export my Spotify library with Claude in Chrome

Copy everything below the line into Claude Code (with the Claude in Chrome extension connected).

---

Export my own Spotify library to a JSON file. This is for personal use, to import into my own music app.

## Setup

- Use the Claude in Chrome tools (`mcp__claude-in-chrome__*`). Load them with one ToolSearch call first.
- Start with `tabs_context_mcp`. Open `https://open.spotify.com/` in a new tab of my already logged-in Chrome.
- If the page shows a "Log in" button instead of my profile, stop and tell me to log in. Do not enter any credentials.
- Do not click anything that changes my library (like, follow, add, remove, create playlist). Read only.

## What to export

- Liked Songs.
- Every playlist in Your Library that I created.
- Every playlist in Your Library that I follow but did not create (mark them `followed`).
- Skip podcasts, episodes, audiobooks and local files.

## How

- Open Your Library and list all playlists first. Note each name and URL (`/playlist/<id>`).
- Open each playlist (and Liked Songs at `/collection/tracks`) one at a time.
- The track list is virtualized: only visible rows exist in the DOM. Scroll step by step, collect the visible rows after every step, and de-duplicate by track order and `spotifyId` (from the track link `/track/<id>`).
- Keep scrolling until the row count matches the track count shown in the playlist header, or no new rows appear after 3 scrolls.
- Prefer `get_page_text` / `read_page` / `javascript_tool` to read rows. Avoid screenshots for data.
- Wait for rows to render after each scroll. If a playlist is empty or unavailable, record it with an empty `tracks` list and list it under `skipped` in your final message.
- Do the playlists one by one and save progress to the output file after each one, so a failure does not lose everything.

## Per track fields

- `title`: track name.
- `artists`: list of artist names, in order.
- `album`: album name (empty string if unknown).
- `durationMs`: duration in milliseconds (convert `m:ss`; `0` if unknown).
- `spotifyId`: id from the track link (`null` if unknown).
- `isrc`: `null` (the web page does not show it).
- `addedAt`: when the track was added to that playlist (or liked), from the "Date added" column, as ISO 8601 with timezone (`null` if the column is missing or empty).
  - Exact dates like `Nov 5, 2024` become `2024-11-05T00:00:00+00:00`.
  - Relative values like `3 days ago` or `2 weeks ago` are counted back from today, at `00:00:00+00:00`.
  - The column hides on narrow windows. If it is not visible, widen the window (or zoom out) before reading rows.

## Getting the data to disk

- Browser tool output is truncated (about 1KB), so the data cannot be copied back in chunks. Do not try.
- Keep the collected data in the Spotify tab (`sessionStorage`) and never close or reload that tab until the file is on disk.
- I approve the download in advance: trigger one browser download of `spotify_export.json` from the Spotify tab (a Blob + `<a download>` click via `javascript_tool`). The file goes to my Downloads folder. Do not ask me again.
- Then use Bash to move it from `~/Downloads/spotify_export.json` into `tools/spotify_export/spotify_export.json` (overwrite the old one if it exists) and validate it there. If the browser saved it with a suffix like `spotify_export (1).json`, use the newest one.
- The file must end up in the current folder's `tools/spotify_export/`. Do not stop at "data is in the browser".

## Output

Final file: `tools/spotify_export/spotify_export.json`, UTF-8, pretty-printed (2 spaces), keeping non-ASCII characters as they are. Set `exportedAt` yourself when you re-write the file after moving it.

```json
{
  "version": 1,
  "exportedAt": "2026-11-25T10:00:00+00:00",
  "playlists": [
    {
      "name": "Liked Songs",
      "kind": "liked",
      "tracks": [
        {
          "title": "Song name",
          "artists": ["Artist One", "Artist Two"],
          "album": "Album name",
          "durationMs": 215000,
          "isrc": null,
          "spotifyId": "4uLU6hMCjMI75M1A2tKUQC",
          "addedAt": "2024-11-05T00:00:00+00:00"
        }
      ]
    },
    {
      "name": "My playlist",
      "kind": "own",
      "owner": "My Name",
      "tracks": []
    },
    {
      "name": "Someone else's playlist",
      "kind": "followed",
      "owner": "Their Name",
      "tracks": []
    }
  ]
}
```

- `kind` is one of `liked`, `own`, `followed`.
- `owner` is omitted for `liked`.
- `exportedAt` is the current time in ISO 8601 with timezone.
- Keep the playlist order as in Your Library, with Liked Songs first.

## Rules

- Do not invent or guess tracks. Only write what you read from the page.
- When done, validate the file: it parses as JSON, every track has a non-empty `title` and at least one artist, every `addedAt` is `null` or a valid ISO 8601 date, and the number of tracks per playlist matches the count on its Spotify page.
- Final message: per-playlist track counts, how many tracks have no `addedAt`, total tracks, any playlist whose count did not match, and the skipped list. Do not paste the JSON.
