<p align="center">
  <img src="https://github.com/user-attachments/assets/74cfc846-a68c-45a4-a8da-a100ffd9e38b" alt="deskinned" width="100%" />
</p>

<h3 align="center">we strip software down to the bone and put a better skin on it.</h3>

<p align="center">
  open source UI theming tools. no paywalls. no telemetry. no bullshit.
</p>

---

### 🔪 what we do

we build tools that let you rip the default skin off the software you use every day and replace it with something that doesn't make your eyes bleed. every tool we ship is open source, privacy-respecting, and built for people who actually give a shit about how their screen looks.

if you spend 8+ hours a day staring at github's default UI and you're fine with it, this org isn't for you. close the tab. for everyone else — welcome to the clinic.

### 🩻 the operating table

| repo | what it does |
|------|-------------|
| **[gitskin](https://github.com/deskinned/gitskin)** | browser extension that rips github's face off and puts a prettier one on |
| **[skinbank](https://github.com/deskinned/skinbank)** | donor skins, carefully preserved. adapters + themes + the public API at `skinbank.gitsk.in` |
| **[deskinned.github.io](https://github.com/deskinned/deskinned.github.io)** | the clinic. walk-in appointments at [gitsk.in](https://gitsk.in) |
| **[biopsy](https://github.com/deskinned/biopsy)** | crawls on github's bed in night and slices it open to see what's inside |
| **[orderly](https://github.com/deskinned/orderly)** | preps the patient, checks vitals, handles paperwork. the API at `api.gitsk.in` |
| **[mugshot](https://github.com/deskinned/mugshot)** | secretly takes photographs of github while its changing skins |

### 🧬 how it works

1. **you install [gitskin](https://github.com/deskinned/gitskin)** — a chrome/firefox extension
2. **you pick a skin** from the [marketplace](https://gitsk.in/themes) or build your own in the extension's live editor
3. **github transforms** — colors, fonts, syntax highlighting, diff views, contribution graphs, everything
4. **github changes its DOM?** — [biopsy](https://github.com/deskinned/biopsy) detects it automatically, patches the adapters, your themes keep working

### 🫀 want to contribute a skin?

write a `.skin` file (it's yaml with a cool extension), submit it through [gitsk.in/submit](https://gitsk.in/submit), or fork [skinbank](https://github.com/deskinned/skinbank) and PR it the old-fashioned way. our [orderly](https://github.com/deskinned/orderly) validates your shit, AI reviews it for security, CI screenshots it on real github pages, and a maintainer merges it. your name on the commit. your skin in the bank. no bullshit contributor license agreements.

**[theme authoring guide →](https://gitsk.in/docs/authoring)**

### 🖤 philosophy

- **zero telemetry.** we don't know who you are and we don't give a fuck.
- **zero paywall.** everything is free. everything is open source. no "premium tier" horseshit.
- **zero corporate aesthetic.** we build tools for people who rice their desktops, not people who rice their quarterly reports.
- **your screen, your goddamn rules.** if you stare at github 8 hours a day, it should look the way you fucking want it to look.

---

<p align="center">
  <a href="https://gitsk.in">gitsk.in</a> · <a href="https://gitsk.in/themes">themes</a> · <a href="https://gitsk.in/docs">docs</a>
</p>

<p align="center">
  <sub>stripping UIs to the bone since 5069 A.D.</sub>
</p>
