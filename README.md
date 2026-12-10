<p align="center"><img src="header.svg" width="100%" alt="Fernando Sanchez. Web security, full-stack developer, Linux."/></p>

<p align="center">
I break things to understand how they work, and I build software that real people use.<br/>
Still studying, no certs yet, so here is the work instead.
</p>

<p align="center"><img src="art/two-sides.svg" width="100%" alt="Two sides. Break: security, covering web, binaries and IoT. Build: software, covering web apps, desktop, games and servers. Both start as a challenge: if I don't know it, I learn it."/></p>

<p align="center"><img src="art/proof.svg" width="100%" alt="850+ commits on Kapitas as its only developer. A fix merged into Prowler, a 15k-star cloud security tool. Two live sites with real users."/></p>

<p align="center">
  <b>Open to:</b> IT support · help desk · junior security · junior developer · data center &nbsp;|&nbsp; Colorado Springs, CO or remote &nbsp;|&nbsp; English / Spanish
</p>

<br/>

## Security

I'm not a professional pentester. Everything here is self-taught: research, labs and a lot of practice, and it's what I'm studying now. I like all of it, but <b>web is where I spend most of my time</b>.

<img src="art/htb.svg" width="100%" alt="Hack The Box profile: yoshibigsmoke5656, level 27."/>

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>Web · main focus</h4>
      IDOR, SQL injection, command injection and broken auth, on Hack The Box and on targets I host myself, including a vulnerable app I wrote to study IDOR.<br/><br/>
      I wrote <a href="https://github.com/YoshiBigSmoke/certsweep"><b>certsweep</b></a>, which maps live sites by country from public certificate logs, without touching a target.<br/><br/>
      Reading other people's code for mistakes is how I found the Prowler bug below.<br/><br/>
      <sub><code>Burp Suite</code> <code>Python</code> <code>Nmap</code> <code>Linux</code></sub>
    </td>
    <td width="33%" valign="top">
      <h4>Binaries</h4>
      I reverse crackmes in Ghidra and write exploits in my own x86-64 lab: stack overflows, shellcode, format strings, ret2libc and ROP.<br/><br/>
      I also took apart a sample of <b>Mozi</b>, an IoT botnet for ARM, and wrote YARA and Suricata rules to detect it.<br/><br/>
      <sub><code>Ghidra</code> <code>radare2</code> <code>GDB</code> <code>YARA</code> <code>C</code></sub>
    </td>
    <td width="33%" valign="top">
      <h4>IoT &amp; wireless</h4>
      I wrote <a href="https://github.com/YoshiBigSmoke/sniky-cho"><b>sniky-cho</b></a>, a terminal tool for passive Wi-Fi recon: it listens in monitor mode and never injects a packet.<br/><br/>
      I test the devices I own, like my smart TV's WebSocket API, and tinker with a Flipper Zero and Raspberry Pi.<br/><br/>
      <sub><code>Bash</code> <code>802.11</code> <code>Flipper Zero</code> <code>Raspberry Pi</code></sub>
    </td>
  </tr>
</table>

<sub>All of it on my own hardware, in my own labs, or on platforms built for it.</sub>

<br/>

<b>A security tool I built:</b> <a href="https://github.com/YoshiBigSmoke/centinela">centinela</a> stops prompt injection before it reaches an AI coding agent. It scans every tool result and quarantines anything suspicious, and I tested it against real attack samples. <sub><code>Python</code> <code>Bash</code></sub>

<br/>

## Open source

<a href="https://github.com/prowler-cloud/prowler/pull/13026"><img src="art/prowler-pr.svg" width="100%" alt="prowler-cloud/prowler #13026, merged: fix(github): read workflow path from current zizmor output"/></a>

[Prowler](https://github.com/prowler-cloud/prowler) scans cloud accounts for security problems. One of its GitHub checks was quietly reporting **PASS for every repository**, because a tool it depends on had renamed a field. I tracked it down, fixed the parser, added tests, and the maintainers merged it.

<br/>

## In production

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://kapi-liga.com"><img src="art/kapitas.jpg" alt="Kapitas: the leagues page, with live leagues, teams and players"/></a>
      <h3><a href="https://kapi-liga.com">Kapitas</a></h3>
      Amateur soccer leagues, start to finish: fixtures, schedules, live results, team and player profiles. Real leagues play on it every week and I'm the only developer.<br/><br/>
      <code>Next.js</code> <code>TypeScript</code> <code>PostgreSQL</code> <code>Prisma</code><br/><br/>
      <a href="https://github.com/YoshiBigSmoke/kapitas-case-study"><b>Read the case study →</b></a><br/>
      <sub>Source is private (commercial project). Built with an AI-assisted workflow.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://netsolutionsecurity.com"><img src="art/net-solution.jpg" alt="Net Solution &amp; Security: home page"/></a>
      <h3><a href="https://netsolutionsecurity.com">Net Solution &amp; Security</a></h3>
      Website for a networking, fiber-optic and CCTV installer in Cancún. I designed it, built it and deployed it, with a one-tap WhatsApp quote for mobile visitors.<br/><br/>
      <code>Next.js</code> <code>TypeScript</code> <code>Tailwind CSS</code><br/><br/>
      <a href="https://netsolutionsecurity.com"><b>Visit the site →</b></a><br/>
      <sub>Source is private (client project).</sub>
    </td>
  </tr>
</table>

<br/>

## Stack

<p>
  <img src="https://img.shields.io/badge/Hack_The_Box-0d0530?style=for-the-badge&logo=hackthebox&logoColor=9FEF00" alt="Hack The Box"/>
  <img src="https://img.shields.io/badge/Ghidra-0d0530?style=for-the-badge&logoColor=3DDC97" alt="Ghidra"/>
  <img src="https://img.shields.io/badge/GDB-0d0530?style=for-the-badge&logoColor=3DDC97" alt="GDB"/>
  <img src="https://img.shields.io/badge/Burp_Suite-0d0530?style=for-the-badge&logo=burpsuite&logoColor=3DDC97" alt="Burp Suite"/>
  <img src="https://img.shields.io/badge/Nmap-0d0530?style=for-the-badge&logoColor=3DDC97" alt="Nmap"/>
  <img src="https://img.shields.io/badge/YARA-0d0530?style=for-the-badge&logoColor=3DDC97" alt="YARA"/>
  <img src="https://img.shields.io/badge/Kali-0d0530?style=for-the-badge&logo=kalilinux&logoColor=3DDC97" alt="Kali Linux"/>
</p>
<p>
  <img src="https://img.shields.io/badge/TypeScript-0d0530?style=for-the-badge&logo=typescript&logoColor=4CC9F0" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/JavaScript-0d0530?style=for-the-badge&logo=javascript&logoColor=4CC9F0" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Python-0d0530?style=for-the-badge&logo=python&logoColor=4CC9F0" alt="Python"/>
  <img src="https://img.shields.io/badge/Bash-0d0530?style=for-the-badge&logo=gnubash&logoColor=4CC9F0" alt="Bash"/>
  <img src="https://img.shields.io/badge/PostgreSQL-0d0530?style=for-the-badge&logo=postgresql&logoColor=4CC9F0" alt="PostgreSQL"/>
</p>
<p>
  <img src="https://img.shields.io/badge/Next.js-0d0530?style=for-the-badge&logo=nextdotjs&logoColor=F72585" alt="Next.js"/>
  <img src="https://img.shields.io/badge/React-0d0530?style=for-the-badge&logo=react&logoColor=F72585" alt="React"/>
  <img src="https://img.shields.io/badge/Node.js-0d0530?style=for-the-badge&logo=nodedotjs&logoColor=F72585" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Tailwind-0d0530?style=for-the-badge&logo=tailwindcss&logoColor=F72585" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Prisma-0d0530?style=for-the-badge&logo=prisma&logoColor=F72585" alt="Prisma"/>
</p>
<p>
  <img src="https://img.shields.io/badge/Linux-0d0530?style=for-the-badge&logo=archlinux&logoColor=A371F7" alt="Linux"/>
  <img src="https://img.shields.io/badge/Docker-0d0530?style=for-the-badge&logo=docker&logoColor=A371F7" alt="Docker"/>
  <img src="https://img.shields.io/badge/Git-0d0530?style=for-the-badge&logo=git&logoColor=A371F7" alt="Git"/>
  <img src="https://img.shields.io/badge/Vercel-0d0530?style=for-the-badge&logo=vercel&logoColor=A371F7" alt="Vercel"/>
  <img src="https://img.shields.io/badge/Cloudflare-0d0530?style=for-the-badge&logo=cloudflare&logoColor=A371F7" alt="Cloudflare"/>
  <img src="https://img.shields.io/badge/DigitalOcean-0d0530?style=for-the-badge&logo=digitalocean&logoColor=A371F7" alt="DigitalOcean"/>
</p>

<sub>Learning now: C and Rust, networking, and studying for Security+.</sub>

<br/>

## The workshop

<sub>Not my main field, but I built them, they work, and each repo explains how to run it.</sub>

<img src="art/workshop.svg" width="100%" alt="Terminal listing of the workshop folder: brinca-ajolote, bedrock-community-server and financial-analyzer."/>

<sub>
  <a href="https://github.com/YoshiBigSmoke/brinca-ajolote">brinca-ajolote</a> ·
  <a href="https://github.com/YoshiBigSmoke/bedrock-community-server">bedrock-community-server</a> ·
  <a href="https://github.com/YoshiBigSmoke/financial-analyzer">financial-analyzer</a>
</sub>
