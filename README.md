# Meridian mod catalog

The list of mods shown on the **Browse** page of [Meridian Manager](https://github.com/Saugataga/Meridian-manager) for Ascension Sandbox. The Manager reads `catalog.json` from this repository.

Mods listed here are made by their authors, not by Meridian. Read a mod's page before you install it.

## Listing your mod

1. Publish your mod as a GitHub release with a `.zip` that holds its `manifest.json` (at the top or in one folder), the same zip players would use with **Install from .zip**.
2. Open a pull request that adds an entry to `catalog.json`. The `id` must match the `id` in your manifest.
3. Updates need no pull request: the Manager finds your newest release by the `asset` pattern.

## Format

```jsonc
{
  "schema": 1,                       // raised only when an older Manager would misread the file
  "mods": [
    {
      "id": "you.yourmod",           // must equal the "id" in the mod's manifest.json
      "name": "Your Mod",
      "author": "you",
      "description": "One or two plain sentences.",
      "repo": "you/your-repo",       // GitHub repository with the releases
      "asset": "YourMod-*.zip",      // release file to install; "*" is the version (YourMod-1.2.0.zip)
      "tags": ["tools"],
      "meridian": "0.3.0",           // optional: oldest Meridian it works with
      "games": ["0.14.11"],          // optional: game versions it was made for (a warning, not a block)
      "homepage": "https://...",     // optional: "Open page" goes here, else to the repository
      "prerelease": false            // optional: also look at pre-releases
    }
  ]
}
```

The Manager picks the newest release (non-draft; pre-releases only with `"prerelease": true`) that has a file matching
`asset`, reads the version from that file name, and installs it with the same checks as **Install from .zip**: the zip must
hold a `manifest.json` with the listed `id`, or nothing changes. Entries missing `id`, `repo` or a `.zip` pattern are skipped.
