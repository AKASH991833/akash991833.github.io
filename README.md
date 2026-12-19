<div align="center">

<img src="screenshots/readme/hero-banner.png" alt="Akash Vishwakarma - Linux System Administrator, Mumbai" width="100%">

### A portfolio that boots like a Linux box and answers commands

<p>
  <a href="https://akash991833.github.io"><img src="https://img.shields.io/website?url=https%3A%2F%2Fakash991833.github.io&label=live%20site&style=for-the-badge&color=2ea043" alt="Live site status"></a>
  <img src="https://img.shields.io/github/last-commit/AKASH991833/akash991833.github.io?style=for-the-badge&color=2ea043" alt="Last commit">
  <img src="https://img.shields.io/github/repo-size/AKASH991833/akash991833.github.io?style=for-the-badge&color=ffb454" alt="Repository size">
  <img src="https://img.shields.io/badge/stack-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-2ea043?style=for-the-badge" alt="Built with HTML, CSS and JavaScript">
</p>

<img src="screenshots/readme/demo.gif" alt="Scrolling through the portfolio: hero terminal, neofetch, skills, projects, certificates" width="100%">

</div>

---

My personal portfolio, for entry-level Linux system administration, junior DevOps and cloud support roles in Mumbai.

The site is one page that behaves like a terminal session: it boots, prints a login, types out who I am, lists my skills as systemd units and shows my projects and certificates as directory listings. There is also a real prompt where a visitor can type commands.

No framework, no build step, no database. Just `index.html`, `terminal.css` and GitHub Pages.

## What is on the page

| Section | Command on screen | What it shows |
| :-- | :-- | :-- |
| `~/home` | `whoami`, `cat role.txt`, `./status.sh` | Boot log, typing animation, a live status list, and the visitor prompt |
| `~/about` | `neofetch` | Tux ASCII art next to user, role, education, home lab and stack |
| `~/skills` | `systemctl list-units --type=skill` | Skill units with `active` or `learning` state and a level bar |
| `~/projects` | `ls -la ~/projects` | 9 project cards in `ls -l` format, each linking to its repository |
| `~/certificates` | `ls ~/certificates` | 13 certificate images, click any one to enlarge it |
| `~/contact` | `cat contact.json` | Contact details as JSON, with clickable email and phone |

## How it compares to a normal template portfolio

| | This site | A typical template |
| :-- | :-- | :-- |
| Page weight | About 31 KB of hand-written HTML and CSS | A framework build plus its dependencies |
| First impression | Terminal window: boot log, typing, matrix rain, CRT scanlines | Cards, hero image, stock photos |
| Interaction | A working prompt with `help`, `whoami`, `skills`, `projects`, `resume` and more | Scroll animations |
| Changing content | Edit one HTML file and push | Rebuild the project and redeploy |
| Hosting | GitHub Pages, free, straight from `main` | A builder plan or separate host |

## Screenshots

<div align="center">

<img src="screenshots/readme/desktop.png" alt="Desktop view of the hero terminal" width="100%">

<em>Desktop - the hero terminal after the boot sequence and typing finish</em>

</div>

<div align="center">

<img src="screenshots/readme/mobile.png" alt="Mobile view of the hero terminal" width="390">

<em>Mobile - same terminal layout, stacked for a phone</em>

</div>

<details>
<summary><b>What is actually running on the page</b></summary>

<br>

- **Boot sequence** - a short systemd-style log (`Mounted /dev/portfolio`, `Started network.service`, `Reached target akash-vishwakarma`) plays over the whole screen on load, then fades out.
- **Typing effect** - each hero line types itself in, one command after another.
- **Matrix rain** - a canvas in the background drops characters and pauses when the tab is hidden.
- **CRT overlay** - a scanline and vignette layer over the page.
- **Live clock** - the status bar shows the visitor's local time, updating every second.
- **Visitor prompt** - the input in the hero runs real commands (below) and echoes them like a shell.
- **Lightbox** - clicking a certificate opens it large, terminal window styled, click the red dot to close.
- **Mobile menu** - the `[menu]` button in the status bar opens the section links on small screens.

</details>

<details>
<summary><b>Commands the visitor prompt accepts</b></summary>

<br>

| Command | Result |
| :-- | :-- |
| `help` | Lists every available command |
| `whoami` | Who the site belongs to |
| `role` | The roles I am applying for |
| `skills` | Skills as one line, with `*` marking what is still learning |
| `projects` | Points to the project grid |
| `open projects` | Scrolls to the project grid |
| `certificates` | Points to the certificate grid |
| `social` | GitHub, LinkedIn and Instagram handles |
| `resume` | Opens the resume PDF |
| `contact` | Email, phone and location |
| `date` | Current date and time |
| `clear` | Clears the output |
| `sudo` | Permission denied |

</details>

<details>
<summary><b>Run it locally</b></summary>

<br>

```bash
git clone https://github.com/AKASH991833/akash991833.github.io.git
cd akash991833.github.io
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Opening `index.html` directly also works; the fonts and icons load from Google Fonts and Font Awesome, so an internet connection is needed for the exact look.

</details>

<details>
<summary><b>Deploy</b></summary>

<br>

The site is served by GitHub Pages from the `main` branch root. A push to `main` goes live in about a minute, with no build step.

```
main
├── index.html          # the whole page: markup, styles hooks, all the JS
├── terminal.css        # terminal theme, layout, animations
├── 1-Akash_Vishwakarma_Resume.pdf
├── krish.jpg           # favicon / avatar
├── screenshots/        # images used in this README
└── *.jpg, *.png        # certificate images shown in ~/certificates
```

</details>

<details>
<summary><b>Accessibility notes</b></summary>

<br>

- The page uses real headings, `nav` links and section ids, so keyboard and screen reader users can move through it without the animations.
- Decorative layers (matrix canvas, CRT overlay, boot log, ASCII art) are marked `aria-hidden`.
- The visitor prompt is a labelled input with a placeholder that says what to type.
- Certificate images carry alt text and open in a lightbox rather than a new tab.

</details>

<div align="center">

<br>

<a href="https://akash991833.github.io">Live site</a> &nbsp;·&nbsp;
<a href="https://github.com/AKASH991833">GitHub</a> &nbsp;·&nbsp;
<a href="https://linkedin.com/in/akash-vishwakarma-48b176258">LinkedIn</a> &nbsp;·&nbsp;
<a href="mailto:akashvishwakarma1262@gmail.com">Email</a> &nbsp;·&nbsp;
<a href="1-Akash_Vishwakarma_Resume.pdf">Resume (PDF)</a>

<sub>Akash Vishwakarma - Mumbai, India - built and maintained by me</sub>

</div>
