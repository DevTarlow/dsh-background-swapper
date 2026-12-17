# Background Swapper

Drop your own photo or wallpaper behind the DeepSeek Harness UI. Open **Swap Background** right above Settings in the left sidebar to upload an image, keep a library of favorites, and dial in the opacity, tint, and blur so your chats stay easy to read over it.

<p>
  <img src="screenshot.png" width="48%" alt="The DeepSeek Harness with an ocean photo behind the interface">
  <img src="screenshot3.png" width="48%" alt="The DeepSeek Harness with a blurred space photo behind the interface">
</p>

Two different backgrounds, with **Blur** turned up on the space shot on the right.

## Install

All you need is DeepSeek Harness (either the web UI or the desktop app).

1. Open **Plugins** in the left sidebar and click **Install**.
2. Paste this repo URL:

   ```
   https://github.com/DevTarlow/dsh-background-swapper
   ```

3. Finish the install and refresh the page.

If you'd rather run a local clone, paste the full folder path into the install box instead (the dialog takes a GitHub URL, a package name, or a local folder). Once it's installed, the plugin stays active across sessions until you remove it.

## Using it

![The Background panel: the current photo, the upload area, the Appearance sliders, and the Recent library](screenshot2.png)

1. Click **Swap Background** above Settings to open the panel.
2. Under **Add a photo**, drop an image onto the box or click **Choose file**. Anything over 2560px on a side gets scaled down in the browser first, and the panel will tell you if it did.
3. Give it a name and hit **Save**. It swaps in right away for the workspace you're in.
4. Pick a look under **Appearance** (**Wallpaper**, **Glass**, or **Solid**) or drag the sliders below it. Everything updates live and auto-saves a moment after you let go.
5. If you find a slider combo you like, click **Save current**, name it, and hit **Save** so you can jump back to it in one click.
6. Click any thumbnail in **Recent** to switch the current workspace's photo, or hit **Turn off** to go back to the stock UI without deleting anything. If the workspace has its own photo, **Follow global default** returns it to whatever photo the other workspaces use.

Press Escape or click outside the panel whenever you want to close it.

## Controls and library

The opacity controls are split into three layers so you can show off the photo behind the app while keeping text easy to read:

- **Background opacity** fades the main backdrop behind the app (starts at 20%). Lowering it lets more of the photo fill the empty space; 0% shows the bare photo.
- **Element opacity** fades cards, inputs, and menus sitting on top (starts at 85%). Bump this up if chats or popups are getting lost in the background.
- **Sidebar opacity** fades the left navigation column on its own (starts at 85%), so you can keep the sidebar readable while the main area goes glassy, or vice versa.
- **Tint** runs from *Darken 100%* to *Lighten 100%* to tone down a bright photo behind light text.
- **Blur** softens the photo from 0 to 24 pixels.

Each slider has a **Reset** link next to it that snaps it back to the default **Wallpaper** value.

The three built-in presets (**Wallpaper**, **Glass**, and **Solid**) only change those three opacity sliders. They leave **Tint** and **Blur** alone, so trying out **Glass** won't mess up a photo adjustment you already set up. You can also save up to six custom looks of your own in that same row (each gets a small × button if you want to remove it later).

**Recent** lists your saved photos newest-first, six per page. You can rename any entry with the pencil icon, delete one with the trash icon, or clear everything with **Remove all photos**.

## Where your photos live

Images and settings are saved inside your Harness data folder, so updating or reinstalling the plugin won't wipe your library:

```
~/.dsh/storages/background-swapper/
├── index.json      names, active photos, slider settings, and saved looks
└── images/         one file per saved photo
```

On Windows, look in `%USERPROFILE%\.dsh\storages\background-swapper` (unless you moved your `.dsh` folder). Because everything lives with the Harness, any browser or desktop window pointed at the same Harness shares the same photos and look.

If you want a backup, copy that folder somewhere safe. If you want a clean slate, delete it and the plugin will recreate an empty one next time it loads.

## Common questions

**The photo is barely visible, or way too strong.**
Adjust **Background opacity**. Lowering it shows more of the photo behind the page, and raising it makes the backdrop more solid. If all three opacity sliders hit 100%, the photo is completely covered (the panel will tell you if that happens).

**Text is hard to read over my background.**
Raise **Element opacity** (or **Sidebar opacity** for the left column) to make the UI panels more solid. You can also add some **Darken** tint or **Blur** to calm down a busy photo without hiding it.

**Why does the sidebar look darker than the main area at the same percentage?**
The sidebar sits over two translucent surfaces stacked together while the main area only has one, so it reads a little more solid at the same number. Drop **Sidebar opacity** slightly if you want them to match.

**What's the difference between Solid and Turn off?**
**Solid** keeps your photo selected in the background while making the UI 100% opaque over it. **Turn off** clears the active background completely. Both leave your photo saved in **Recent**.

**Where did my saved look go?**
It shows up right in the preset row next to **Wallpaper**, **Glass**, and **Solid**, with a small × to delete it. Saved looks live in `index.json`, so they sync across any browser or desktop window using the same Harness (up to six total).

**What image formats work?**
PNG, JPEG, WebP, GIF, and AVIF. Animated GIFs stay animated and are never resized. SVG files are blocked.

**Why did my photo lose its date/location or look slightly different?**
Anything over 2560px on a side gets scaled down and re-encoded in the browser before upload, which drops camera metadata like the date and location.

**Can I set a different background per workspace?**
Yes. Pick a photo while a workspace is open and that workspace remembers it, so switching workspaces swaps between their photos. A workspace with no photo of its own follows the global default, which is the most recent photo you picked. Turning a workspace's photo off keeps it off even if the default changes; **Follow global default** drops that workspace's own choice and picks up the default again.

**Can I set a different background per chat session?**
No. Background choices follow workspaces, not individual chats or side conversations.

## Optional settings

You can tweak four defaults in [cordis.patch.yml](cordis.patch.yml) (restart the Harness after editing):

| Setting | Default | What it changes |
| --- | --- | --- |
| `pageSize` | `6` | Photos shown per page in **Recent**. |
| `maxImageBytes` | `16777216` (16 MB) | Largest photo file accepted on upload. |
| `maxDimension` | `2560` | Longest side an image gets scaled down to before saving. |
| `dataDir` | empty | Custom folder for photos and `index.json`. Empty uses the default `.dsh` path above. |

If you don't want plugin updates to overwrite your tweaks, put the override in your Harness profile's patch file instead:

```yaml
- id: background-swapper
  config:
    pageSize: 9
    maxImageBytes: 33554432
```

A fresh install starts on the **Wallpaper** preset (**Background opacity** 20%, **Element opacity** and **Sidebar opacity** 85%) with **Tint** at *None* and **Blur** off. **Reset** next to any slider sends it back to those defaults.

## Removing it

Open **Plugins**, find **dsh-background-swapper**, and uninstall it. The UI goes right back to normal. Your saved photos stay in the storage folder above, so delete that folder yourself if you want the disk space back.

## For developers

Two main files and a storage helper, with no build step:

| File | Runs in | Owns |
| --- | --- | --- |
| [index.js](index.js) | the Harness | `apply(ctx, config)` and the `/__background-swapper` routes |
| [store.js](store.js) | the Harness | `index.json` and `images/` on disk |
| [client.js](client.js) | the browser | the background painter and the sidebar panel |

A few things to know before changing it:

- Both halves import only what the runtime gives them (`node:` built-ins on the host, `react` in the browser). That's what lets it load on a released `dsh` with no compile step.
- The photo paints onto `html::before` behind everything else, leaving the app's own elements untouched.
- The see-through effect overrides the theme's background CSS variables using `color-mix()` across three groups (backdrop, raised elements, sidebar), so Harness class name changes won't break it.
- Everything the panel renders goes through React, so disabling or uninstalling the plugin removes all UI and styles without leaving anything behind.
- Uploads are validated on both sides (`maxImageBytes` on the host, `maxDimension` in the browser), and image IDs are looked up in `index.json` so requests never touch arbitrary disk paths.
- `PATCH /state` returns `400` if it sees an unknown field. Because the host and browser halves load separately, this stops a newer browser tab from silently dropping a setting on an older host process.
- Slider defaults live in `DEFAULT_SETTINGS` inside [store.js](store.js) and get returned by `GET /list` so **Reset** stays in sync. The **Wallpaper** preset in [client.js](client.js) mirrors those same numbers, so update both together if you change them.

Run the tests with:

```sh
npm test
```

Both suites finish in under a second without a browser. [test/host.test.mjs](test/host.test.mjs) mounts the routes on `node:http` and checks the real HTTP surface, and [test/client.test.mjs](test/client.test.mjs) runs the browser bundle against a stub loader to verify registrations, emitted CSS, and the preset row.

Edit `client.js` and refresh the page, or edit `index.js`, `store.js`, or `cordis.patch.yml` and restart the Harness. Check [AGENTS.md](AGENTS.md) for the full dev loop.

## License

[MIT](LICENSE)
