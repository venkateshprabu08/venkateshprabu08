<a href="https://venkateshprabu.me"><img src="assets/banner.svg" width="100%" alt="Hi! I'm Venkatesh. I make old machines do new tricks. AI Developer Intern at Infologia, building linus, my Linux home server."></a>

<p align="center">
  <a href="https://venkateshprabu.me"><img src="https://img.shields.io/badge/website-venkateshprabu.me-0b5e5a?style=for-the-badge" alt="Website: venkateshprabu.me"></a>
  <a href="https://www.linkedin.com/in/venkateshprabu08"><img src="https://img.shields.io/badge/LinkedIn-venkateshprabu08-22418d?style=for-the-badge" alt="LinkedIn: venkateshprabu08"></a>
  <a href="mailto:venkatesh08private@gmail.com"><img src="https://img.shields.io/badge/email-say%20hi-5a3570?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me"></a>
  <a href="https://linus.tail16ef75.ts.net/"><img src="https://img.shields.io/badge/music%20demo-live-8a2f48?style=for-the-badge" alt="Live music demo"></a>
</p>

## `$ whoami`

```text
name        Venkatesh Prabu
education   B.E. Computer Science
work        AI Developer Intern @ Infologia
loves       configuring Linux until a small machine uses every core,
            megabyte and disk it has
how         a sudden spark -> dig until I really get it -> build, break, fix
```

I had an old desktop sitting unused, so I turned it into **linus**, my own Linux home server. Now it streams my music, backs up my photos, blocks ads for the whole house and shows me live stats, all in Docker.

## 🐧 linus, my homelab

<a href="https://venkateshprabu.me/homelab/"><img src="assets/homelab-diagram.png" width="100%" alt="Architecture diagram of linus: my devices reach it over Tailscale, public visitors reach the music demo through Tailscale Funnel and the website through Cloudflare; services include Homepage, Navidrome, Immich, Portainer, Pi-hole, File Browser and OpenSSH, with storage on a 1 TB disk."></a>

| | |
|---|---|
| **host** | old HP desktop · Intel Pentium J3710 (4 cores) · 1 TB disk · Ubuntu Server 24.04 |
| **services** | Immich (photo backup) · Navidrome (music) · Pi-hole (ad blocking) · Homepage + Glances (live stats) · Portainer |
| **access** | Tailscale private VPN; nothing opened on the router |
| **security** | ufw deny-by-default · SSH keys only · non-root containers with memory limits |
| **health** | weekly SMART disk self-tests · memory log every 5 minutes |

**→ [See how it all connects](https://venkateshprabu.me/homelab/)**

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 🎧 Lo-fi music server

My own Spotify-style music server built on Navidrome, shared publicly through Tailscale Funnel without opening a single router port. The demo library holds 214 licence-free tracks, and there's a guest login so anyone can press play.

**[▶ Open the demo](https://linus.tail16ef75.ts.net/)** · [How it works](https://venkateshprabu.me/music/)

`Navidrome` `Docker` `Tailscale Funnel` `Creative Commons`

</td>
<td width="50%" valign="top">

### 📝 venkateshprabu.me

My portfolio: hand-written HTML and CSS, no framework. Scrapbook paper, handwritten notes and terminal windows. It lives on GitHub and Cloudflare deploys every push.

**[Visit the site](https://venkateshprabu.me)** · [Source](https://github.com/venkateshprabu08/venkateshprabu-site)

`HTML` `CSS` `GitHub` `Cloudflare`

</td>
</tr>
</table>

## 🧰 Tech I use

**Linux & servers**<br>
<img src="https://img.shields.io/badge/Ubuntu%20Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu Server">
<img src="https://img.shields.io/badge/Linux-1f1b16?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">
<img src="https://img.shields.io/badge/systemd-0b5e5a?style=for-the-badge" alt="systemd">
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash">

**Containers & networking**<br>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white" alt="Tailscale">
<img src="https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white" alt="WireGuard">
<img src="https://img.shields.io/badge/Pi--hole-96060C?style=for-the-badge&logo=pihole&logoColor=white" alt="Pi-hole">
<img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare">

**Web & code**<br>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
<img src="https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS">
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
<img src="https://img.shields.io/badge/Python%20(learning)-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python (learning)">

## 📈 GitHub stats

<p align="center">
  <img src="profile-summary-card-output/solarized/0-profile-details.svg" width="100%" alt="Contributions over time">
</p>
<p align="center">
  <img src="profile-summary-card-output/solarized/3-stats.svg" width="49%" alt="GitHub stats">
  <img src="profile-summary-card-output/solarized/2-most-commit-language.svg" width="49%" alt="Most used languages by commits">
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=venkateshprabu08&hide_border=true&border_radius=12&background=fdf6e3&ring=0b5e5a&fire=E95420&currStreakLabel=0b5e5a&sideLabels=586e75&currStreakNum=1f1b16&sideNums=1f1b16&dates=586e75&stroke=e4dcc6" alt="GitHub streak">
</p>
<p align="center"><sub>stats cards rebuilt daily by a GitHub Action in this repo</sub></p>

## 🗺️ Next up

- [ ] **Linux administration** (in progress): go deeper into systemd, networking and security
- [ ] **Python for AI**: build on what I use in my internship
- [ ] **Finance certification**: learn the finance side alongside tech
- [ ] **Own music app**: a custom web player on top of my music server

## 🎧 Off the clock

📚 **reading**: books, plus a lot of Linux docs and man pages<br>
🎶 **lo-fi**: lo-fi beats and white noise while I work ([listen on my demo server](https://linus.tail16ef75.ts.net/))<br>
🐧 **tinkering**: yes, tinkering with linus counts as a hobby too

---

<p align="center"><code>visitor@github:~$ ▮</code><br><sub>thanks for stopping by! say hi on <a href="https://www.linkedin.com/in/venkateshprabu08">LinkedIn</a> or at <a href="https://venkateshprabu.me">venkateshprabu.me</a></sub></p>
