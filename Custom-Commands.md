Please share useful custom commands here!

See [documentation/config-file.md] for how to use this.

Tip: Here’s a way to find how many built-in Firefox commands are implemented:

1. Go to [about:config] and make sure that `devtools.chrome.enabled` is set to `true`.
2. Open the [browser console].
3. Run the following code:

   ```js
   Array.map(document.querySelectorAll('command'), command => `${command.id}: ${command.getAttribute('oncommand')}`).join('\n')
   ```

   That prints a list of command names and the code they use.

[documentation/config-file.md]: https://github.com/akhodakivskiy/VimFx/blob/master/documentation/config-file.md
[about:config]: http://kb.mozillazine.org/About:config
[browser console]: https://developer.mozilla.org/en-US/docs/Tools/Browser_Console

### New tab next to current

Note that this requires that new tabs are focused (opened in the foreground)! (They do so by default.)

```js
let {commands} = vimfx.modes.normal
vimfx.addCommand({
  name: 'open_tab_next_to_current',
  description: 'New tab next to current',
  category: 'tabs',
  order: commands.tab_new.order + 1,
}, (args) => {
  let {vim} = args
  let {gBrowser} = vim.window
  let newTabPosition = gBrowser.selectedTab._tPos + 1
  commands.tab_new.run(args)
  vim.window.setTimeout(() => {
    gBrowser.moveTabTo(gBrowser.selectedTab, newTabPosition)
  }, 0) // <-- See note below
})
```

Note: If you use [Tree Style Tab] you might have to increase the timeout (`0` in the above code) to something like `40`.

[Tree Style Tab]: https://addons.mozilla.org/firefox/addon/tree-style-tab/

### Open new tab and focus Search Bar

```js
let {commands} = vimfx.modes.normal
vimfx.addCommand({
  name: 'tab_new_and_focus_search_bar',
  description: 'Open new tab and focus Search Bar',
  category: 'tabs',
  order: commands.tab_new.order + 1,
}, args => {
  commands.tab_new.run(args)
  commands.focus_search_bar.run(args)
})
```

### Zoom

```js
vimfx.addCommand({
  name: 'zoom_in',
  description: 'Zoom in',
}, ({vim}) => {
  vim.window.FullZoom.enlarge()
})
```

You can also replace `enlarge` with `reduce` to zoom out, and with `reset` to reset to 100%.

### Bookmark page

```js
vimfx.addCommand({
  name: 'bookmark_page',
  description: 'Bookmark page',
}, ({vim}) => {
  let {window} = vim
  window.PlacesCommandHook.bookmarkCurrentPage(true, window.PlacesUtils.bookmarksMenuFolderId)
})
```

The above is equivalent to the Firefox default shortcut `<c-d>`.

### Search bookmarks

```js
let {commands} = vimfx.modes.normal
vimfx.addCommand({
  name: 'search_bookmarks',
  description: 'Search bookmarks',
  category: 'location',
  order: commands.focus_location_bar.order + 1,
}, (args) => {
  commands.focus_location_bar.run(args)
  args.vim.window.gURLBar.value = '* '
})
```

You may also want to read more about [handy location bar features].

[handy location bar features]: https://github.com/akhodakivskiy/VimFx/blob/master/documentation/handy-standard-firefox-features.md#the-address-bar

### Open a specific URL

```js
vimfx.addCommand({
  name: 'goto_downloads',
  description: 'Downloads',
}, ({vim}) => {
  vim.window.gBrowser.loadURI('about:downloads')
})
```

Replace `loadURI` with `loadOneTab` to open in a new tab instead.

Here are some URLs you might find interesting (they should be self-explanatory):

- `about:downloads`
- `about:preferences`
- `about:addons`

Like `about:` pages? Go to `about:about` to list them all!

### Search for the selected text

```js
vimfx.addCommand({
  name: 'search_selected_text',
  description: 'Search for the selected text'
}, ({vim}) => {
  let {messageManager} = vim.window.gBrowser.selectedBrowser
  let callback = ({data: {selection}}) => {
    messageManager.removeMessageListener('VimFx-config:selection', callback)
    let inTab = true // Change to `false` if you’d like to search in current tab.
    vim.window.BrowserSearch.loadSearch(selection, inTab)
  }
  messageManager.addMessageListener('VimFx-config:selection', callback)
  messageManager.sendAsyncMessage('VimFx-config:getSelection')
})
```

Frame script code:

```js
addMessageListener('VimFx-config:getSelection', ({data: {exampleValue}}) => {
  let selection = content.getSelection().toString()
  sendAsyncMessage('VimFx-config:selection', {selection})
})
```

### Blacklist domain using a prompt

```js
let {commands} = vimfx.modes.normal
vimfx.addCommand({
  name: 'blacklist',
  description: 'Blacklist domain'
}, args => {
  let {vim} = args
  let {window} = vim
  let promptService = Cc['@mozilla.org/embedcomp/prompt-service;1']
    .getService(Components.interfaces.nsIPromptService);
  let location = new window.URL(window.gBrowser.selectedBrowser.currentURI.spec)
  let domain = location.host || location.href
  let outValue = {value: `*${domain}*`}
  let ok = promptService.prompt(
    vim.window,
    'Blacklist domain',
    'Add the following to the blacklist:',
    outValue, null, {}
  )
  if (ok) {
    vimfx.set('black_list', `${vimfx.get('black_list')} ${outValue.value}`)
    commands.reload.run(args)
  }
})
```

### Web console

```js
vimfx.addCommand({
  name: 'web_console',
  description: 'Web console',
}, ({vim}) => {
  vim.window.gDevToolsBrowser.selectToolCommand(vim.window.gBrowser, 'webconsole')
})
```

The above is equivalent to the Firefox default shortcut `<c-K>`. Alternatively, you can use the following to toggle the developer tools instead:

```js
vim.window.gDevToolsBrowser.toggleToolboxCommand(vim.window.gBrowser)
```

### Move tab to index

This command moves the current tab before tab number _count._

```js
vimfx.addCommand({
  name: 'tab_move_to_index',
  description: 'Move tab to index',
  category: 'tabs',
  order: commands.tab_move_forward.order + 1,
}, ({vim, count}) => {
  if (count === undefined) {
    vim.notify('Provide a count')
    return
  }
  let {window} = vim
  window.setTimeout(() => {
    let {selectedTab} = window.gBrowser
    if (selectedTab.pinned) {
      vim.notify('Run from a non-pinned tab')
      return
    }
    let newPosition = window.gBrowser._numPinnedTabs + count - 1
    window.gBrowser.moveTabTo(selectedTab, newPosition)
  }, 0)
})
```

Tip: Add the following to [custom styling] to make it easier to work out which number to type. It turns the tab close buttons into numbers until you hover the tab:

```css
#TabsToolbar {
  counter-reset: tabs-counter;
}

.tab-close-button:not([pinned]) {
  visibility: hidden;
  display: block;
  color: inherit;
  counter-increment: tabs-counter;

  &::before {
    content: counter(tabs-counter);
    visibility: visible;
    font-weight: normal;
    font-style: normal;
  }
}
```

### Close tabs to the left

```js
let {commands} = vimfx.modes.normal
vimfx.addCommand({
  name: 'tab_close_to_start',
  description: 'Close tabs to the left',
  category: 'tabs',
  order: commands.tab_close_to_end.order + 1,
}, ({vim}) => {
  let {gBrowser} = vim.window
  Array.slice(gBrowser.tabs, gBrowser._numPinnedTabs, gBrowser.selectedTab._tPos)
    .forEach(tab => gBrowser.removeTab(tab))
})
```

### Click the [NoScript] button

```js
vimfx.addCommand({
  name: 'noscript_click_toolbar_button',
  description: 'NoScript',
}, ({vim}) => {
  vim.window.document.getElementById('noscript-tbb').click()
})
```

[NoScript]: https://addons.mozilla.org/firefox/addon/noscript/

### Play a link with an external media player

config.js:
```js
const Cc = Components.classes;
const Ci = Components.interfaces;

const mpv_path = "/usr/bin/mpv"
const mpv_options = "--video-unscaled=yes --ytdl-raw-options=format=best"

vimfx.addCommand({
    name: 'play_with_mpv',
    description: 'Play the focused link with MPV'
}, function(args) {
    var {messageManager} = args.vim.browser
    var callback = ({data: {href}}) => {
        messageManager.removeMessageListener('VimFx-config:currentHref', callback)
        console.log('href', href)

        var url = href;

        var file = Cc["@mozilla.org/file/local;1"].createInstance(Ci.nsIFile);
        file.initWithPath(mpv_path);

        // create an nsIProcess
        var process = Cc["@mozilla.org/process/util;1"].createInstance(Ci.nsIProcess);
        process.init(file);

        var args = mpv_options.split(" ");

        // Checks if running on Youtube
        if (url.indexOf("youtube.com") > -1) { // url is Youtube link

            // Parses url params to an object returning object like:
            // {"v":"g04s2u30NfQ","index":"3","list":"PL58H4uS5fMRzmMC_SfMelnCoHgB8COa5r"}
            var qs = (function(a) {
                if (a == "") return {};
                var b = {};
                for (var i = 0; i < a.length; ++i) {
                    var p = a[i].split('=', 2);
                    if (p.length == 1)
                        b[p[0]] = "";
                    else
                        b[p[0]] = decodeURIComponent(p[1].replace(/\+/g, " "));
                }
                return b;
            })(url.substr(1).split('&'));

            if (qs["list"] && qs["index"]) { // we have the playlist and the video index

                // args could be: ["--video-unscaled=yes","--ytdl-raw-options=format=best"]
                // so checking for ytdl-raw-options
                var ytdlRawOptionsIndex = -1;
                for (var i = 0; i < args.length; i++) {
                    if (args[i].indexOf("ytdl-raw-options") > -1) {
                        ytdlRawOptionsIndex = i;
                        break;
                    };
                };

                // Change ytdl-raw-options or add it to args if not exist
                if (ytdlRawOptionsIndex > -1) {
                    args[ytdlRawOptionsIndex] += ",yes-playlist=,playlist-start=" + qs["index"];
                } else {
                    args.push("--ytdl-raw-options=yes-playlist=,playlist-start=" + qs["index"]);
                };
            };
        };

        console.log("Args are:", args)
        args.push(url);

        // process.run(false, args, args.length);
        process.runAsync(args, args.length);
    }
    messageManager.addMessageListener('VimFx-config:currentHref', callback)
    messageManager.sendAsyncMessage('VimFx-config:getCurrentHref')
})

vimfx.set('custom.mode.normal.play_with_mpv', 'M')
```
frame.js:
```js
addMessageListener('VimFx-config:getCurrentHref', () => {
  let {href} = content.document.activeElement
  sendAsyncMessage('VimFx-config:currentHref', {href})
})
```
Sorry for hairy code :)