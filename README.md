# open-obsidian

A one-page redirect from an https link to an Obsidian URI, for apps that open only http, https and mailto links (tldraw office, for one).

```
https://longle611.github.io/open-obsidian/#vault=<vault>&file=<path>%23<heading>
  -> obsidian://open?vault=<vault>&file=<path>%23<heading>
```

- Values are URI-encoded as Obsidian expects (`/` as `%2F`, `#` as `%23`, space as `%20`). `path=<absolute path>` and `paneType=tab|split|window` work too.
- The part after `#` is never sent to the server, so GitHub sees no vault or file name.
- The page only builds `obsidian://open?...` links; anything else is refused.
- The browser asks once whether to open Obsidian, and leaves the tab open.
