<h1 align="center">𝚅𝚒𝚖𝚒𝚞𝚖 browser‑extension</h1>

> [𝚅𝚒𝚖𝚒𝚞𝚖](https://vimium.github.io) is a browser‑extension which provides keyboard‑shortcuts for navigation＆control in the spirit of the 𝚅𝚒𝚖 text‑editor…
* Navigate the web without touching the mouse.
* Use a clever highlighting method to click on links.
* Customize your keyboard shortcuts.
* View an in‑page help‑dialog to see your personalized‑shortcuts.
---
* [`𝐆𝐢𝐭𝐇𝐮𝐛` 𝘳𝘦𝘱𝘰𝘴𝘪𝘵𝘰𝘳𝘺＋𝘥𝘰𝘤𝘶𝘮𝘦𝘯𝘵𝘢𝘵𝘪𝘰𝘯](https://github.com/philc/vimium)
* As of this writing, it should be available for most Chrome, Edge, or Firefox based browsers…
---
### Keyboard Bindings

Modifier keys are specified as `<c-x>`, `<m-x>`, and `<a-x>` for `ctrl+x`, `meta+x`, and `alt+x` respectively.
For `shift+x` and `ctrl-shift-x`, just type `X` and `<c-X>`.
See the next section for how to customize these bindings.

Once you have 𝚅𝚒𝚖𝚒𝚞𝚖 installed, you can see this list of key bindings at any time by typing `?`.

Navigating the current page:

    ?       show the help dialog for a list of all available keys
    h       scroll left
    j       scroll down
    k       scroll up
    l       scroll right
    gg      scroll to top of the page
    G       scroll to bottom of the page
    d       scroll down half a page
    u       scroll up half a page
    f       open a link in the current tab
    F       open a link in a new tab
    r       reload
    gs      view source
    i       enter insert mode -- all commands will be ignored until you hit Esc to exit
    yy      copy the current url to the clipboard
    yf      copy a link url to the clipboard
    gf      cycle forward to the next frame
    gF      focus the main/top frame

Navigating to new pages:

    o       Open URL, bookmark, or history entry
    O       Open URL, bookmark, history entry in a new tab
    b       Open bookmark
    B       Open bookmark in a new tab

Using find:

    /       enter find mode
              -- type your search query and hit enter to search, or Esc to cancel
    n       cycle forward to the next find match
    N       cycle backward to the previous find match

For advanced usages, learn about [regular expressions](https://github.com/philc/vimium/wiki/Find-Mode) on the 𝚅𝚒𝚖𝚒𝚞𝚖 wiki.

Navigating your history:

    H       go back in history
    L       go forward in history

Manipulating tabs:

    J, gT   go one tab left
    K, gt   go one tab right
    g0      go to the first tab. Use ng0 to go to n-th tab
    g$      go to the last tab
    ^       visit the previously-visited tab
    t       create tab
    yt      duplicate current tab
    x       close current tab
    X       restore closed tab (i.e. unwind the 'x' command)
    T       search through your open tabs
    W       move current tab to new window
    <a-p>   pin/unpin current tab

Using marks:

    ma, mA  set local mark "a" (global mark "A")
    `a, `A  jump to local mark "a" (global mark "A")
    ``      jump back to the position before the previous jump
              -- that is, before the previous gg, G, n, N, / or `a

Additional advanced browsing commands:

    ]], [[  Follow the link labeled 'next' or '>' ('previous' or '<')
              - helpful for browsing paginated sites
    <a-f>   open multiple links in a new tab
    gi      focus the first (or n-th) text input box on the page. Use <tab> to cycle through options.
    gu      go up one level in the URL hierarchy
    gU      go up to root of the URL hierarchy
    ge      edit the current URL
    gE      edit the current URL and open in a new tab
    zH      scroll all the way left
    zL      scroll all the way right
    v       enter visual mode; use p/P to paste-and-go, use y to yank
    V       enter visual line mode
    R       Hard reload the page (skip the cache)

> 𝚅𝚒𝚖𝚒𝚞𝚖 supports command repetition so, for example, hitting `5t` will open 5 tabs in rapid succession. `<Esc>` (or `<c-[>`) will clear any partial commands in the queue and will also exit insert or find modes.
* There are additional commands which aren't included in this summary list; refer to the help dialog (type `?`) for a more complete list.
---
### Custom Key Mappings
You may remap or unmap any of the default key bindings in the "Custom key mappings" on the options
page.

Enter one of the following key mapping statements per line:

- `map key command`: Maps a key to a 𝚅𝚒𝚖𝚒𝚞𝚖 command (overrides Chrome’s default behavior for that
  key, if any).
- `unmap key`: Unmaps a key and restores Chrome’s default behavior (if any).
- `unmapAll`: Unmaps all bindings. This is useful if you want to completely wipe 𝚅𝚒𝚖𝚒𝚞𝚖’s defaults
  and start from scratch with your own setup.

Examples:

- `map <c-d> scrollPageDown` maps ctrl+d to scrolling the page down. Chrome’s default behavior of
  showing a bookmark dialog is suppressed.
- `map r reload hard` maps the r key to reloading the page, and also includes the "hard"
  option to hard-reload the page.
- `unmap <c-d>` removes any mapping for `ctrl+d` and restores Chrome’s default behavior.
- `unmap r` removes any mapping for the `r` key.

See the 𝚅𝚒𝚖𝚒𝚞𝚖 [docs](https://vimium.github.io/commands/) for every 𝚅𝚒𝚖𝚒𝚞𝚖 command and its options.

You can add comments to key mappings by starting a line with `"` or `#`.

The following special keys are available for mapping:

- `<c-*>`, `<a-*>`, `<s-*>`, `<m-*>` for `ctrl`, `alt`, `shift`, and `meta` (`command` on Mac) respectively with any key. Replace `*` with the key of choice.
- `<left>`, `<right>`, `<up>`, `<down>` for the arrow keys.
- `<f1>` through `<f12>` for the function keys.
- `<space>` for the space key.
- `<tab>`, `<enter>`, `<delete>`, `<backspace>`, `<insert>`, `<home>` and `<end>` for the corresponding non‑printable keys.

Shifts are automatically detected so, for example, `<c-&>` corresponds to `ctrl+shift+7` on an English keyboard.

### More documentation
* [FAQ](https://github.com/philc/vimium/wiki/FAQ)
* [Command listings](https://vimium.github.io/commands/)
* [𝚅𝚒𝚖𝚒𝚞𝚖’s GitHub wiki](https://github.com/philc/vimium/wiki): documents the more advanced features.
---
### Release Notes
See the 𝚅𝚒𝚖𝚒𝚞𝚖 [CHANGELOG](https://github.com/philc/vimium/blob/master/CHANGELOG.md) for the major changes included in each of its releases.