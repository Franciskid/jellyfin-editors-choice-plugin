# Editor's Choice for Jellyfin: Netflix-style featured home banner slider

This repository is a maintained fork of
[lachlandcp/jellyfin-editors-choice-plugin](https://github.com/lachlandcp/jellyfin-editors-choice-plugin)
for Jellyfin 12.1+ that adds a full-width Netflix-style featured banner slider to the Jellyfin Web
home screen, with faster ordered image loading and an optional poster layout for hero mode.

`Jellyfin 12.1+` · `.NET 10` · `Jellyfin Web` · `File Transformation & JS Injector` · `optional hero poster mode`

## About this fork

Two changes separate this fork from upstream:

- The banner loads the visible slide first and fetches other slides only as you approach them, while
  **Reduce image sizes** requests smaller image dimensions and lets browsers cache the client script
  (also proposed upstream in [#105](https://github.com/lachlandcp/jellyfin-editors-choice-plugin/pull/105)).
- Hero mode includes an optional poster layout with a poster card, detail pills, and slide dots.
  Turn on **Use poster design** alongside the hero style in the plugin settings to use it. The
  design and much of its code come from
  [NekoShinobi's fork](https://github.com/NekoShinobi/jellyfin-editors-choice-plugin), which has
  more styling options if you want them.

This fork requires Jellyfin 12.1 or later. Because it shares the same plugin ID as the original, add
only one of the two repositories in Jellyfin.

## About

Editor's Choice is a plugin for the Jellyfin Web UI that adds a full-width slider to the home page
to feature selected content, similar to the Netflix home screen.

The plugin draws featured content from a specified user's favourited items, new releases, or a
random selection of shows and films, optionally filtered by minimum community or critic rating.

**Default mode**

![Jellyfin Editor's Choice default featured banner slider on the home screen](example.png)

**Hero mode**

![Jellyfin Editor's Choice hero mode featured banner on the home screen](example-hero.png)

Note that the plugin only works for the web UI (and therefore also the mobile app), but does not and can not work for the Android TV app or other apps due to limitations of those platforms.

## Installation
There are four ways to install this plugin.

The first step is to install this plugin by adding the repository:

1. Add `https://raw.githubusercontent.com/Franciskid/jellyfin-editors-choice-plugin/main/manifest.json` as a Jellyfin plugin repository
2. Install **Editor's Choice** from the repository

By default, Editor's Choice automatically uses the first available frontend injection method in this order:

1. File Transformation
2. JavaScript Injector
3. Direct `jellyfin-web/index.html` injection

You can override the automatic selection under **Editor's Choice → Technical settings**. Install either of the two helper plugins below to avoid direct changes to Jellyfin Web.

### Option 1: Install the File Transformation plugin (recommended)
The easiest way to load the frontend script is to use the [File Transformation plugin](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation):

3. Add `https://www.iamparadox.dev/jellyfin/plugins/manifest.json` as a plugin source repository on your Jellyfin server.
4. Find "File Transformation" in the list and install it.
5. Restart server

### Option 2: Install the JavaScript Injector plugin
Alternatively, install [JavaScript Injector](https://github.com/n00bcodr/Jellyfin-JavaScript-Injector). Editor's Choice registers its frontend loader automatically; no script needs to be pasted into the injector settings.

3. Add the JavaScript Injector repository that matches your Jellyfin version.
4. Find "JavaScript Injector" in the plugin catalog and install it.
5. Restart server.

### Option 3: Direct script injection
If neither helper plugin is available, **Editor's Choice** falls back to injecting the necessary script into the main web file. This requires correct permissions.

3. Make sure the user executing the Jellyfin server application has permissions to write to the `jellyfin-web/index.html` file.
4. Restart server.

**The client script will fail to inject automatically into the jellyfin-web server if there is a difference in permission between the owner of the web files (root, or www-data, etc.) and the executor of the main jellyfin-server. This often happens because...**
* **Docker** - the container is being run as a non-root user while having been built as a root user, causing the web files to be owned by root. To solve this, you can remove any lines like `User: 1000:1000`, `GUID:`, `PID:`, etc. from the jellyfin docker compose file.
* **Install from distro repositories** - the jellyfin-server will execute as the `jellyfin` user while the web files will be owned by `root`, `www-data`, etc. This can *likely* be fixed by adding the `jellyfin` (or whichever user your main jellyfin server runs as) user to the same group the jellyfin-web folders are owned by. You should only do this if they are owned by a group other than root, and will have to lookup how to manage permissions on your specific distro.

### Option 4: Manually insert script tag
The final way is to manually amend the `jellyfin-web/index.html` file yourself.

If you manually insert the script tag, you will have to manually insert it on every Jellyfin update, as the index.html file will get overwritten.

3. Select "Disabled / manual injection" under **Editor's Choice → Technical settings**.
4. In Jellyfin's program files, open `jellyfin-web/index.html`.
5. Before the `</body>` tag, insert the following: `<script plugin="EditorsChoice" defer="defer" src="/editorschoice/script"></script>`. If you have a base path set, change `src="/editorschoice/script"` to `src="/YOUR_BASE_PATH/editorschoice/script"`.
6. Clear your site cookies / local storage to get rid of the cached index file and receive a new one from the server.

## Other Jellyfin plugins

- [ShareLinks for Jellyfin](https://github.com/Franciskid/jellyfin-plugin-sharelinks): temporary expiring guest share links and SyncPlay watch parties for any item in your Jellyfin library, with server-enforced confinement.
- [AI Search for Jellyfin](https://github.com/Franciskid/jellyfin-plugin-ai-search): natural-language and semantic library search with a local vector index for Ollama and OpenAI-compatible APIs.
- [Keycloak Sync for Jellyfin](https://github.com/Franciskid/jellyfin-plugin-keycloak-sync): Keycloak sign-in for TV, mobile, desktop, and web clients without LDAP, with Keycloak-to-Jellyfin and Seerr sync.

## License

Originally created by [lachlandcp](https://github.com/lachlandcp/jellyfin-editors-choice-plugin),
with fork changes by [Franciskid](https://github.com/Franciskid). Licensed under the [MIT License](LICENSE).
