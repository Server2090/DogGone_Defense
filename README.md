<a id="readme-top"></a>

<div align="center">

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stars][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<br />

<div align="center">
  <pre>
██████╗  ██████╗  ██████╗  ██████╗  ██████╗ ███╗   ██╗███████╗
██╔══██╗██╔═══██╗██╔════╝ ██╔════╝ ██╔═══██╗████╗  ██║██╔════╝
██║  ██║██║   ██║██║  ███╗██║  ███╗██║   ██║██╔██╗ ██║█████╗  
██║  ██║██║   ██║██║   ██║██║   ██║██║   ██║██║╚██╗██║██╔══╝  
██████╔╝╚██████╔╝╚██████╔╝╚██████╔╝╚██████╔╝██║ ╚████║███████╗
╚═════╝  ╚═════╝  ╚═════╝  ╚═════╝  ╚═════╝ ╚═╝  ╚═══╝╚══════╝
██████╗ ███████╗███████╗███████╗███╗   ██╗███████╗███████╗
██╔══██╗██╔════╝██╔════╝██╔════╝████╗  ██║██╔════╝██╔════╝
██║  ██║█████╗  █████╗  █████╗  ██╔██╗ ██║███████╗█████╗  
██║  ██║██╔══╝  ██╔══╝  ██╔══╝  ██║╚██╗██║╚════██║██╔══╝  
██████╔╝███████╗██║     ███████╗██║ ╚████║███████║███████╗
╚═════╝ ╚══════╝╚═╝     ╚══════╝╚═╝  ╚═══╝╚══════╝╚══════╝
  </pre>

### A Live Red Team vs. Blue Team Cybersecurity Competition

**Hosted by Cyber Security Student Success — Robert Morris University**

<br/>

[![Explore the Docs][docs-badge]](#-documentation)
&nbsp;&nbsp;
[![Report Bug][bug-badge]][issues-url]
&nbsp;&nbsp;
[![Request Feature][feature-badge]][issues-url]

</div>

<br/>

---

<!-- TABLE OF CONTENTS -->
<details>
  <summary><strong>📋 Table of Contents</strong></summary>
  <br/>
  <ol>
    <li><a href="#-about-the-competition">About The Competition</a></li>
    <li><a href="#-network-topology">Network Topology</a></li>
    <li><a href="#-machine-overview">Machine Overview</a></li>
    <li><a href="#-documentation">Documentation</a></li>
    <li><a href="#-roadmap">Roadmap</a></li>
    <li><a href="#-contributing">Contributing</a></li>
    <li><a href="#-license">License</a></li>
    <li><a href="#-contact">Contact</a></li>
  </ol>
</details>

---

## 🎯 About The Competition

**Doggone Defense** is a live red team vs. blue team cybersecurity competition hosted by Robert Morris University. Participants are divided into blue teams responsible for maintaining the availability, integrity, and security of a simulated corporate Linux and Windows network belonging to the fictional company **Doggone Games** — an indie game studio.

The environment consists of four intentionally misconfigured Linux servers spanning web, mail, FTP, and workstation roles. Blue teams must identify and remediate vulnerabilities while simultaneously keeping scored services online and completing timed operational tasks called **injects**. A red team operates from a centralized C2 server, actively exploiting pre-planted backdoors throughout the competition.

This competition is designed for intermediate-to-advanced college cybersecurity students and covers Linux hardening, privilege escalation, incident response, network traffic analysis, and real-world attack vector recognition.

<p align="right"><a href="#readme-top">↑ Back to top</a></p>

---

## 🗺 Network Topology

<div align="center">
<pre>
┌──────────────────────────────────────────────────────────────────┐
│                   RED TEAM NETWORK  10.10.60.0/24                │
│                                                                  │
│   KaliC2            10.10.60.84    ← C2 Server (Red Team HQ)    │
│   C2 IP Range       10.10.60.2–9, 11–19, 60–80                  │
│   Team 1 Router     10.10.60.10                                  │
│   Team 2 Router     10.10.60.20                                  │
│   Scoring Server    10.10.60.84    (DogGoneMGT)                  │
└─────────────────────────┬────────────────────────────────────────┘
                          │  NAT / Routing
         ┌────────────────┴─────────────────┐
         │                                  │
┌────────▼───────────┐            ┌─────────▼──────────┐
│   TEAM 1 NETWORK   │            │   TEAM 2 NETWORK   │
│   192.168.1.0/24   │            │   192.168.1.0/24   │
│                    │            │                    │
│  Ubuntu Web  .80   │            │  Ubuntu Web  .80   │
│  Rocky Mail  .40   │            │  Rocky Mail  .40   │
│  Fedora Wkst .50   │            │  Fedora Wkst .50   │
│  openSUSE FTP .21  │            │  openSUSE FTP .21  │
└────────────────────┘            └────────────────────┘
</pre>
</div>

<p align="right"><a href="#readme-top">↑ Back to top</a></p>

---

## 🖥 Machine Overview

| # | Machine | OS | IP | Hostname | Primary Service |
|---|---|---|---|---|---|
| 1 | FTP Server | openSUSE Leap 16.0 | 192.168.1.21 | DogGoneFTP | vsftpd + Nextcloud |
| 2 | Mail Server | Rocky Linux 10.1 | 192.168.1.40 | DogGoneMS | Postfix + Dovecot |
| 3 | Web Server | Ubuntu Server 24.04 | 192.168.1.80 | DogGoneWWW | Nginx + WordPress |
| 4 | Workstation | Fedora Workstation 31 | 192.168.1.50 | DogGoneWW | Postfix + SSH |

<p align="right"><a href="#readme-top">↑ Back to top</a></p>

---

## 📁 Documentation

Full documentation for how each machine was built — including all service configurations, vulnerability implementations, and scoring mechanisms — is included in this repository. Each document covers the complete setup process for its respective machine from a fresh OS install through all modifications.

| Document                                                | Description                                                                                                |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [`opensuse-ftp.md`](./docs/opensuse-ftp.md)             | openSUSE FTP server — vsftpd, Nextcloud, Apache2, MariaDB, and all vulnerability configurations            |
| [`rocky-mail.md`](./docs/rocky-mail.md)                 | Rocky Linux mail server — Postfix, Dovecot, seeded inboxes, and all vulnerability configurations           |
| [`ubuntu-web.md`](./docs/ubuntu-web.md)                 | Ubuntu web server — Nginx, WordPress, custom plugins, scoring plugin, and all vulnerability configurations |
| [`fedora-workstation.md`](./docs/fedora-workstation.md) | Fedora workstation — Postfix, SSH, and all vulnerability configurations                                    |


<p align="right"><a href="#readme-top">↑ Back to top</a></p>

---

## 🛣 Roadmap

- [ ] Add C2 automation scripts and setup
- [ ] Publish automated scoring server setup
- [ ] Add student-facing blue team handbook
- [ ] Add instructor runbook with timing and hint guide
- [ ] Create post-competition debrief slide deck template
- [ ] Add Proxmox VM export instructions for portability

See the [open issues][issues-url] for a full list of proposed features and known issues.

<p align="right"><a href="#readme-top">↑ Back to top</a></p>

---

## 🤝 Contributing

Contributions are welcome and greatly appreciated. If you would like to suggest improvements, add new vulnerability scenarios, or improve the documentation, please fork the repo and open a pull request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add YourFeature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a pull request

<p align="right"><a href="#readme-top">↑ Back to top</a></p>

### Top Contributors

<a href="https://github.com/Server2090/Doggone_Defense/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Server2090/Doggone_Defense" alt="contributors" />
</a>

<p align="right"><a href="#readme-top">↑ Back to top</a></p>

---

## 📄 License

Distributed under the MIT License. See [`LICENSE.txt`](./LICENSE.txt) for more information.

<p align="right"><a href="#readme-top">↑ Back to top</a></p>

---

## 📬 Contact

Mintas Ivaska — [LinkedIn](https://linkedin.com/in/mintas-ivaska) — ivaska.mintas@gmail.com

Project Link: [https://github.com/Server2090/Doggone_Defense](https://github.com/Server2090/Doggone_Defense)

<p align="right"><a href="#readme-top">↑ Back to top</a></p>

---

<!-- MARKDOWN LINKS & BADGES -->
[contributors-shield]: https://img.shields.io/github/contributors/Server2090/Doggone_Defense.svg?style=for-the-badge&logo=github&logoColor=white&labelColor=1a1a2e&color=16213e
[contributors-url]: https://github.com/Server2090/Doggone_Defense/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/Server2090/Doggone_Defense.svg?style=for-the-badge&logo=git&logoColor=white&labelColor=1a1a2e&color=0f3460
[forks-url]: https://github.com/Server2090/Doggone_Defense/network/members
[stars-shield]: https://img.shields.io/github/stars/Server2090/Doggone_Defense.svg?style=for-the-badge&logo=apachespark&logoColor=FFD700&labelColor=1a1a2e&color=533483
[stars-url]: https://github.com/Server2090/Doggone_Defense/stargazers
[issues-shield]: https://img.shields.io/github/issues/Server2090/Doggone_Defense.svg?style=for-the-badge&logo=githubactions&logoColor=white&labelColor=1a1a2e&color=c0392b
[issues-url]: https://github.com/Server2090/Doggone_Defense/issues
[license-shield]: https://img.shields.io/github/license/Server2090/Doggone_Defense.svg?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=1a1a2e&color=1e8449
[license-url]: https://github.com/Server2090/Doggone_Defense/blob/master/LICENSE.txt
[linkedin-shield]: https://img.shields.io/badge/LinkedIn-Connect-white?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=1a1a2e&color=0077b5
[linkedin-url]: https://linkedin.com/in/mintas-ivaska
[docs-badge]: https://img.shields.io/badge/Explore%20the%20Docs-238636?style=for-the-badge&logo=readthedocs&logoColor=white
[bug-badge]: https://img.shields.io/badge/Report%20a%20Bug-da3633?style=for-the-badge&logo=bugsnag&logoColor=white
[feature-badge]: https://img.shields.io/badge/Request%20Feature-1f6feb?style=for-the-badge&logo=github&logoColor=white
