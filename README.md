<p align="center">
  <img src="extension/public/icon/128.png" width="64" height="64" alt="">
</p>

<h1 align="center">pagecue</h1>

<p align="center">
  <b>Speaker notes for any web page, written with Claude.</b><br>
  They sit in a private window that follows the page as you scroll,<br>
  and change whenever you ask.
</p>

<p align="center">
  <a href="https://github.com/pakothealpaco/pagecue/actions/workflows/ci.yml"><img src="https://github.com/pakothealpaco/pagecue/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
  <a href="https://chromewebstore.google.com/detail/pagecue/jibijhbomdnhdoddcfncbcfgbgnokcan"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-available-blue" alt="Chrome Web Store: available"></a>
</p>

<p align="center">
  <img src="docs/images/demo.gif" alt="A report shared in a meeting on the left; on the right, the private pagecue prompter moves to the matching cue as the page scrolls">
</p>

pagecue gives any web page a presenter view: a report, a dashboard, a site you made with Claude. Tell Claude what you want to say, and it writes a short cue for each part of the page. Share only the page, and your cues follow along in a window no one else sees.

<p align="center">
  <a href="https://chromewebstore.google.com/detail/pagecue/jibijhbomdnhdoddcfncbcfgbgnokcan"><b>Add to Chrome</b></a> (free) &nbsp;·&nbsp; <a href="https://usepagecue.com/demo/">Demo report</a> &nbsp;·&nbsp; <a href="https://usepagecue.com/guide/">Guide</a>
</p>

## Install

1. **[Add pagecue to Chrome](https://chromewebstore.google.com/detail/pagecue/jibijhbomdnhdoddcfncbcfgbgnokcan)** from the Chrome Web Store. To try it, open the [demo report](https://usepagecue.com/demo/) and click the pagecue icon: the cues are already there.
2. **Add pagecue to Claude**, so Claude can write your cues:
   - **claude.ai and the Claude app:** in **Plugins → Add → Add marketplace**, enter `pakothealpaco/pagecue` and add **pagecue**. [Step by step](https://usepagecue.com/guide/claude/apps/), including live changes in the Claude app.
   - **Claude Code** (live changes need Node 20 or later):

     ```
     /plugin marketplace add pakothealpaco/pagecue
     /plugin install pagecue@pagecue
     ```

The extension also works without Claude, with cues you write yourself.

## How it works

1. **Ask Claude**, in claude.ai, the Claude app or Claude Code:
   > Add presenter cues to this report. On the revenue chart I want to say September doubled March.

   Claude asks once what you want to say, then writes the cues. When Claude builds the report, they come inside it.
2. **Open the page and click the pagecue icon.** The prompter opens in its own window with your cues.
3. **Rehearse.** *"Shorten cue 3." "Add a cue here about the price."* In Claude Code or the Claude app, every change shows up at once, with Undo. Or double-click a cue and change it yourself.
4. **Present.** Share only the page's tab or window in Zoom, Meet or Teams, not your whole screen. Scroll, and the right cue lights up; click a cue, and the page scrolls to it.

## Good to know

- **Private.** No account, no cloud. Cues stay on your computer, and pagecue reaches a page only when you click it there.
- **Any page, any language.** Long reports, dashboards, web apps, Claude artifacts and local files.
- **Section lines** (<kbd>L</kbd>) show on the page where each cue starts. Viewers see them, so turn them off before you present.
- **Early beta**, made and tested for Chrome. Edge, Brave and Arc should work too. [Bug reports](https://github.com/pakothealpaco/pagecue/issues/new/choose) are welcome.

More in [the guide](https://usepagecue.com/guide/). For developers: [how it works](docs/how-it-works.md), the [cue file format](https://usepagecue.com/guide/reference/cue-file/), [Claude tools](https://usepagecue.com/guide/reference/claude-tools/), [privacy](PRIVACY.md) and [security](SECURITY.md).

## Contributing

Bug reports, ideas and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) has the build, the tests and the checks.

## License

[MIT](LICENSE)

---

<p align="center">
  Made by <a href="https://github.com/pakothealpaco">Paco the Alpaca</a>.
</p>
