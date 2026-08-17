<h1 align="center">🔨 ProfileForge</h1>

<p align="center">
<b>Build a beautiful GitHub profile README in seconds — no sign-up, no backend, 100% in your browser.</b>
</p>

<p align="center">
<a href="https://kerim-myratlyev.github.io/profileforge/">🚀 Live Demo</a>
·
<a href="#features">Features</a>
·
<a href="#how-it-works">How it works</a>
</p>

---

Your GitHub profile README is the first thing people see when they visit your profile — but writing one by hand means wrestling with HTML alignment, shields.io badge URLs, and half a dozen stats widgets. **ProfileForge** turns that into a two-minute job: fill in a few fields, toggle the widgets you want, and copy clean, ready-to-paste markdown.

Everything runs client-side in a single HTML file. Nothing you type is uploaded anywhere.

## 📸 Preview

<p align="center">
  <img src="https://github.com/user-attachments/assets/ce30a2ca-b978-4645-a6ed-82786b474122" alt="ProfileForge live editor — form on the left, live README preview on the right" width="820" />
</p>

## Features

- **Live preview** — see your profile render as you type, side by side with the raw markdown.
- **Tech-stack badges** — click to toggle 20+ languages and tools; generates proper `shields.io` badges with logos.
- **Stats widgets** — GitHub stats card, streak stats, top languages, trophy case, and visitor counter, all optional.
- **Animated typing header** — turns your tagline into an animated SVG banner.
- **Social links** — X, LinkedIn, website, and email badges.
- **One-click export** — copy the markdown or download `README.md`.
- **Zero dependencies** — no build step, no npm, no tracking. Just open `index.html`.

## How it works

1. Open the [live demo](https://kerim-myratlyev.github.io/profileforge/) (or clone and open `index.html` locally).
2. Enter your GitHub username and a few details.
3. Toggle the widgets and skills you want.
4. Click **Copy markdown**.
5. Create a repo named exactly the same as your username (e.g. `octocat/octocat`), paste into its `README.md`, and commit.

That special repo's README shows up right at the top of your GitHub profile. Done.

## Run locally

```bash
git clone https://github.com/Kerim-Myratlyev/profileforge.git
cd profileforge
# then just open index.html in any browser — no server needed
```

## Why the widgets need your real username

The stats cards (github-readme-stats, streak-stats, trophies) render live from GitHub's public API using the username you enter, so they stay current on your profile automatically. ProfileForge just wires up the correct URLs for you.

## Contributing

Issues and PRs are welcome — new badge logos, widget options, and themes are all fair game. See the open issues for ideas.

## License

[MIT](LICENSE) © Kerim Myratlyev
