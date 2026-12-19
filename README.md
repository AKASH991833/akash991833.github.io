<p align="center">
  <a href="https://akash991833.github.io">Live site</a> ·
  <a href="1-Akash_Vishwakarma_Resume.pdf">Resume</a> ·
  <a href="https://github.com/AKASH991833">GitHub</a> ·
  <a href="https://linkedin.com/in/akash-vishwakarma-48b176258">LinkedIn</a>
</p>

<img alt="Akash Vishwakarma, Linux System Administrator, Mumbai. The cover shows the live portfolio's terminal window with whoami, cat role.txt and ./status.sh, next to the name and role." src="screenshots/readme/cover.png" width="100%">

<p align="center">
  <b>A portfolio that boots like a Linux box and answers commands.</b><br>
  It prints a login, types out who I am, lists my skills as systemd units and shows my projects as <code>ls -l</code>.<br>
  One HTML file, one stylesheet, no framework, no build step.
</p>

<table align="center">
  <tr>
    <td align="center" width="25%"><h3>31 KB</h3>for the whole page<br><sub>23 KB of HTML and 8 KB of CSS, nothing else</sub></td>
    <td align="center" width="25%"><h3>14</h3>commands the prompt answers<br><sub>from <code>help</code> to <code>sudo</code></sub></td>
    <td align="center" width="25%"><h3>9 + 13</h3>projects and certificates<br><sub>a directory listing and a click-to-enlarge grid</sub></td>
    <td align="center" width="25%"><h3>0.41 s</h3>to first paint<br><sub>headless Chrome, 1440 px wide, 19 Dec 2026</sub></td>
  </tr>
</table>

<p align="center">
  <a href="https://akash991833.github.io"><img alt="Live site: up" src="https://img.shields.io/website?url=https%3A%2F%2Fakash991833.github.io&label=live%20site&labelColor=232326&color=2ea043"></a>
  <a href="https://github.com/AKASH991833/akash991833.github.io/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/AKASH991833/akash991833.github.io?label=last%20commit&labelColor=232326&color=2ea043"></a>
  <a href="https://github.com/AKASH991833/akash991833.github.io"><img alt="Repository size" src="https://img.shields.io/github/repo-size/AKASH991833/akash991833.github.io?label=repo&labelColor=232326&color=3d3d44"></a>
  <img alt="GitHub Pages, served from main" src="https://img.shields.io/badge/GitHub%20Pages-from%20main-3d3d44?labelColor=232326">
  <img alt="HTML, CSS and JavaScript, no framework" src="https://img.shields.io/badge/stack-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-3d3d44?labelColor=232326">
</p>

<p align="center">
  <a href="https://akash991833.github.io"><img alt="Open the live site" src="https://img.shields.io/badge/Open_the_live_site-2EA043?style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <a href="1-Akash_Vishwakarma_Resume.pdf"><img alt="Download the resume (PDF)" src="https://img.shields.io/badge/Resume_(PDF)-232326?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"></a>
  <a href="https://github.com/AKASH991833/akash991833.github.io"><img alt="Read the source" src="https://img.shields.io/badge/Source-232326?style=for-the-badge&logo=github&logoColor=white"></a>
  <br>
  <a href="https://github.com/AKASH991833"><img alt="GitHub profile" src="https://img.shields.io/badge/GitHub-232326?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://linkedin.com/in/akash-vishwakarma-48b176258"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:akashvishwakarma1262@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-232326?style=flat-square&logo=gmail&logoColor=white"></a>
  <br>
  <sub>Built by one person, between job applications. Open to Linux System Administrator, Junior DevOps and Cloud Support roles in Mumbai.</sub>
</p>

> [!NOTE]
> **Every screenshot and the animation in this README are real captures of [akash991833.github.io](https://akash991833.github.io)**, taken in headless Chrome on 19 December 2026 at 1440 px and 390 px wide. Nothing here is a mockup, and the numbers are measured from the page itself.

<table>
  <tr>
    <td width="33%" valign="top">
      <b>It boots</b><br>
      A systemd-style boot log plays over the screen, then fades into a terminal that types its own commands, one line at a time.
    </td>
    <td width="33%" valign="top">
      <b>It answers</b><br>
      The prompt under the hero is real: 14 commands, from <code>whoami</code> to <code>sudo</code>, with a reply for each one.
    </td>
    <td width="33%" valign="top">
      <b>It is one file</b><br>
      <code>index.html</code> holds the markup and the script, <code>terminal.css</code> holds the look. Edit, push, live in a minute.
    </td>
  </tr>
</table>

<img alt="The hero: a terminal window with whoami, cat role.txt, cat location.txt and ./status.sh, then the visitor prompt, above three buttons: ./view_projects.sh, wget resume.pdf and ./contact.sh" src="screenshots/readme/hero.png" width="100%">

<sub>The first screen: status bar, boot log finished, typing done, and the visitor prompt waiting. The three buttons under the window jump to projects, open the resume PDF and open the contact card.</sub>

<img alt="The portfolio scrolling from the hero to the footer: hero terminal, neofetch, skill units, project grid, certificates and the contact card" src="screenshots/readme/demo.gif" width="100%">

<sub>The whole page in eight seconds, captured at 1280 px: hero, about, skills, projects, certificates, contact.</sub>

## What loads

<img alt="The prompt answering help and skills: available commands, then linux, bash, python, git, mysql/postgresql, networking, docker*, aws*, kubernetes*" src="screenshots/readme/prompt.png" width="100%">

<sub>Typing <code>help</code> and then <code>skills</code> in the visitor prompt. The replies are plain text in the same window.</sub>

The page is one HTML file and one stylesheet. There is no framework, no bundler, no database and no API call: everything the page needs to think with is in a single inline script at the bottom of the HTML.

| What | Measured |
| :-- | --: |
| `index.html` | 22,966 bytes |
| `terminal.css` | 8,305 bytes |
| Page weight, page itself | 31 KB |
| JavaScript libraries | none |
| Build step | none |
| DOM nodes | 345 |
| Page height at 1440 px | 5,018 px |
| First contentful paint | 0.41 s |

The fonts (Fira Code, JetBrains Mono) come from Google Fonts and the footer icons from Font Awesome on cdnjs, so the page needs a connection for the exact look. Without one it still renders, in the system's monospace font.

<details>
<summary><b>What runs in the browser</b></summary>

<br>

- **Boot sequence** - a short systemd-style log (`Mounted /dev/portfolio`, `Started network.service`, `Reached target akash-vishwakarma`) plays over the whole screen on load, then fades out.
- **Typing effect** - each hero command types itself in, one after another, 45 ms per character.
- **Matrix rain** - a canvas behind everything drops characters and pauses when the tab is hidden.
- **CRT overlay** - a fixed scanline layer over the page, multiplied into the colours.
- **Live clock** - the status bar shows the visitor's local time, updated every second.
- **Visitor prompt** - the input in the hero runs real commands and echoes them like a shell.
- **Lightbox** - clicking a certificate opens it large in a terminal window; click anywhere or press `Esc` to close.
- **Scroll reveal** - sections fade in with an IntersectionObserver, and the skill bars fill when they come into view.
- **Mobile menu** - the `[menu]` button in the status bar opens the section links below 820 px.

</details>

## The prompt answers

| Command | What it prints |
| :-- | :-- |
| `help` | The list of every command |
| `whoami` | `visitor - but this site belongs to Akash Vishwakarma` |
| `role` | Linux System Administrator, Junior DevOps, Cloud Support |
| `skills` | One line of skills, `*` marking what is still being learned |
| `projects` | Points at the project grid, or run `open projects` to scroll there |
| `open projects` | Scrolls to `~/projects` |
| `certificates` | Points at the certificate grid |
| `social` | GitHub, LinkedIn and Instagram handles |
| `resume` | Opens the resume PDF in a new tab |
| `contact` | Email, phone and location |
| `date` | The visitor's own date and time |
| `clear` | Clears the output |
| `exit` | `there is no escape. the terminal is eternal.` |
| `sudo` | `permission denied: nice try.` |

Anything else gets `command not found: <what you typed> - try 'help'`.

## About, as neofetch

<img alt="neofetch: the Tux ASCII art next to user, role, also fits, education, location, shell, stack, home lab, interests and uptime, then a four-line note about the home lab and the first role" src="screenshots/readme/about.png" width="100%">

The about section is `neofetch`: the penguin on the left, the facts on the right, and a short note underneath about the home lab, the automation work and the role I am looking for. It reads as one command's output instead of a paragraph about myself.

<details>
<summary><b>Why the prompt exists at all</b></summary>

<br>

A portfolio for Linux work should let a recruiter do the thing the job is about: type a command and read the output. Every reply is written the way a real shell would answer, including the joke ones, and nothing on the page is hidden behind the prompt - the sections are all below it, so a visitor who never types anything still sees everything.

The prompt is a labelled input with a placeholder that says what to type, so it also works with a screen reader and a keyboard alone.

</details>

## Skills as systemd units

<img alt="systemctl list-units --type=skill: twelve units with active or learning state and a level bar, from linux-admin.service and distros.service to kubernetes.service and aws-cloud.service" src="screenshots/readme/skills.png" width="100%">

Twelve units, nine `active` and three `learning`, each with the real detail under the name: users and groups, permissions, ACL, LVM basics, processes, services, logs and cron for `linux-admin.service`; RHEL, CentOS, Ubuntu, Fedora, Debian and Kali on VMware, VirtualBox and dual-boot for `distros.service`.

The bars fill as the section scrolls into view. Docker, Kubernetes and AWS are marked `learning` on purpose - they are fundamentals, not things I claim to run in production.

## Projects as a directory listing

<img alt="ls -la ~/projects: nine cards in ls -l format, furni-billing-software, ac-service-management, anshaircool.com, carpenter-website, duplicate-file-remover, file-organizer, attendance-management, weather-website and data-analysis-ai, each with a description, stack tags and a link" src="screenshots/readme/projects.png" width="100%">

Nine cards, each in `ls -l` form with its own stack tags, and each one links to the repository:

| Project | What it is | Stack |
| :-- | :-- | :-- |
| [furni-billing-software](https://github.com/AKASH991833/Furni_Billing_Software) | Desktop billing software for a furniture business, with Excel export | Python, Desktop, Excel |
| [ac-service-management](https://github.com/AKASH991833/AC_Service_Management) | AC service business: customer website plus desktop billing software | Web, Desktop, Business |
| [anshaircool.com](https://github.com/AKASH991833/anshaircool.com) | Business website for Ansh Air Cool, frontend and backend | Web, Frontend, Backend |
| [carpenter-website](https://github.com/AKASH991833/Carpenter_Website) | Platform for contractors to present their work | Next.js, TypeScript |
| [duplicate-file-remover](https://github.com/AKASH991833/duplicate-file-remover) | Finds duplicate files and lets you choose what to remove | Python, Tkinter |
| [file-organizer](https://github.com/AKASH991833/File-Organizer) | Sorts messy folders into organized directories | Python, Automation |
| [attendance-management](https://github.com/AKASH991833/Attendance_management_sys) | Attendance system with teacher and super-admin workflows | Python |
| [weather-website](https://github.com/AKASH991833/Weather_Website) | Forecasts and air-quality info | Node.js, JavaScript, API |
| [data-analysis-ai](https://github.com/AKASH991833/Data_Analysis_using-Ai) | Dataset exploration and visualizations | Next.js, Data |

The footer of the section points at [github.com/AKASH991833](https://github.com/AKASH991833?tab=repositories) for the rest.

## Certificates

<img alt="ls ~/certificates: thirteen certificates in a grid, Intel AI Appreciate and AI Aware, Deloitte Data Analysis, SkillUp ChatGPT for Data Analysis, SQL for Data Analysis and Intro to Data Analytics, HackerRank Python, SQL and JavaScript, Ethical Hacking, MS Excel, HackerRank Problem Solving and a Deloitte internship declaration" src="screenshots/readme/certificates.png" width="100%">

Thirteen certificates, from the Intel AI For All stages and Deloitte's Data Analytics job simulation to HackerRank Python, SQL and JavaScript, plus a Deloitte internship declaration. Every one opens full size in a terminal-styled lightbox rather than a new tab:

<img alt="A certificate opened in the lightbox: a terminal window titled AI Appreciate certificate, the Intel and Digital India certificate filling it" src="screenshots/readme/lightbox.png" width="100%">

<sub>The lightbox: same window chrome as the hero, the certificate at full width, click anywhere or press <code>Esc</code> to close.</sub>

## On a phone

<img alt="The portfolio on a 390 px phone: the status bar with the menu button, the terminal stacked, and the project cards one per row" src="screenshots/readme/mobile.png" width="390">

The same page at 390 px: the terminal stacks, the project grid becomes one card per row, and the status bar swaps the section links for a `[menu]` button.

## Contact

<img alt="cat contact.json: name, email, phone, github, linkedin, location and open_to as JSON, with each value clickable" src="screenshots/readme/contact.png" width="100%">

The last section is the contact card as JSON, with every value clickable: email, phone, GitHub and LinkedIn.

## How it compares

| | This site | A typical template portfolio |
| :-- | :-- | :-- |
| Page weight | 31 KB of hand-written HTML and CSS | A framework build plus its dependencies |
| First impression | A terminal window: boot log, typing, matrix rain, scanlines | A hero image, cards and stock photos |
| Interaction | A working prompt with 14 commands | Scroll animations |
| Changing content | Edit one HTML file and push | Rebuild the project, then redeploy |
| Hosting | GitHub Pages, free, straight from `main` | A builder plan or a separate host |
| Time to first paint | 0.41 s | Depends on the bundle |

## Open it

<p align="center">
  <a href="https://akash991833.github.io"><img alt="Open the live site" src="https://img.shields.io/badge/Open_the_live_site-2EA043?style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <a href="1-Akash_Vishwakarma_Resume.pdf"><img alt="Download the resume (PDF)" src="https://img.shields.io/badge/Resume_(PDF)-232326?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"></a>
</p>

<details>
<summary><b>Run it locally</b></summary>

<br>

```bash
git clone https://github.com/AKASH991833/akash991833.github.io.git
cd akash991833.github.io
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Opening `index.html` directly works too; the fonts and icons load from Google Fonts and Font Awesome, so a connection is needed for the exact look.

| Key | What happens |
| :-- | :-- |
| `Tab` | Moves through the status bar links, the three hero buttons, the prompt and every project card |
| `Enter` in the prompt | Runs the command |
| `Esc` | Closes the certificate lightbox |

</details>

<details>
<summary><b>Deploy and file layout</b></summary>

<br>

GitHub Pages serves the repository root from `main`. A push goes live in about a minute, with no build step and no action to run.

```
main
├── index.html          # the whole page: markup, hooks, all of the script
├── terminal.css        # terminal theme, layout, animations
├── 1-Akash_Vishwakarma_Resume.pdf
├── krish.jpg           # favicon / avatar
├── screenshots/        # the images used in this README
└── *.jpg, *.png        # the certificates shown in ~/certificates
```

</details>

<details>
<summary><b>Accessibility notes</b></summary>

<br>

- Real headings, `nav` links and section ids, so keyboard and screen reader users can move through the page without the animations.
- Decorative layers (the matrix canvas, the CRT overlay, the boot log, the ASCII art) are marked `aria-hidden`.
- The visitor prompt is a labelled input whose placeholder says what to type.
- Every certificate image has alt text and opens in a lightbox, not a new tab.
- No animation is needed to read anything on the page: the sections are static content that fades in.

</details>

<details>
<summary><b>How the images in this README were taken</b></summary>

<br>

Headless Chrome, 1440 × 1250 at 2× for the desktop captures and 390 × 844 at 3× for the phone, on 19 December 2026. The page was loaded from the live URL, the boot log and typing animation were allowed to finish, each section was scrolled into view so the reveal and the skill bars had run, and then the band was captured. The prompt shot is the real `help` and `skills` replies typed into the input. The animation is 20 frames of the page scrolling from the hero to the footer, at 2.5 frames per second.

</details>

## What this is

My portfolio, for entry-level Linux system administration, junior DevOps and cloud support work in Mumbai. I am Akash Vishwakarma, BCA 2026, and I run a home lab across RHEL, CentOS, Ubuntu, Fedora, Debian and Kali on VMware, VirtualBox, dual-boot and physical machines.

The site is a terminal because that is the part of the work I like most, and because it says more about me in five seconds than a page of cards would. Everything on it is real: the projects link to their repositories, the certificates are the certificates, and the resume PDF is the one I send to recruiters.

<div align="center">

<br>

<a href="https://akash991833.github.io">Live site</a> &nbsp;·&nbsp;
<a href="https://github.com/AKASH991833">GitHub</a> &nbsp;·&nbsp;
<a href="https://linkedin.com/in/akash-vishwakarma-48b176258">LinkedIn</a> &nbsp;·&nbsp;
<a href="mailto:akashvishwakarma1262@gmail.com">Email</a> &nbsp;·&nbsp;
<a href="1-Akash_Vishwakarma_Resume.pdf">Resume (PDF)</a>

<sub>Akash Vishwakarma - Mumbai, India - session closed</sub>

</div>
