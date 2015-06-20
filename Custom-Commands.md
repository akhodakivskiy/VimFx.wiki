Please share useful custom commands here!

See [documentation/config-file.md] for how to use this.

[documentation/config-file.md]: https://github.com/akhodakivskiy/VimFx/blob/develop/documentation/config-file.md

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