Please share useful custom commands here!

See [documentation/config-file.md] for how to use this.

[documentation/config-file.md]: https://github.com/akhodakivskiy/VimFx/blob/develop/documentation/config-file.md

### New tab next to current

Note that this requires that new tabs are focused (opened in the foreground)! (They do so by default.)

```js
    let {commands} = vimfx.modes.normal
    vimfx.addCommand({
      name: 'open_tab_text_to_current',
      description: 'New tab next to current',
      category: 'tabs',
      order: commands.tab_new.order + 1,
    }, (args) => {
      let {gBrowser} = args.vim.rootWindow
      let newTabPosition = gBrowser.selectedTab._tPos + 1
      commands.tab_new.run(args)
      gBrowser.moveTabTo(gBrowser.selectedTab, newTabPosition)
    })
```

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