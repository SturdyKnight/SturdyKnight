<a href="https://sturdyknight.github.io/My-website/">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:9580cf,50:7ccbff,100:fbbf1a&height=190&section=header&text=Suraj%20Shankhpal&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Cybersecurity%20%C2%B7%20IoT%20%C2%B7%20Full-Stack%20%C2%B7%20Pune%2C%20India&descSize=17&descAlignY=60" width="100%" alt="Suraj Shankhpal: Cybersecurity, IoT and Full-Stack Developer, Pune, India" />
</a>

<p align="center">
  <a href="https://sturdyknight.github.io/My-website/"><img src="https://img.shields.io/badge/Website-sturdyknight.github.io-9580cf?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://www.linkedin.com/in/suraj-shankhpal-010a35271"><img src="https://img.shields.io/badge/LinkedIn-Suraj%20Shankhpal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:surajsproductivitymail@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.instagram.com/capzi.e"><img src="https://img.shields.io/badge/Instagram-capzi.e-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

## About me

I'm **Suraj Shankhpal**, a **cybersecurity and IoT** developer from **Pune, India**. I build hardware security tools on the ESP32, write the firmware that runs them, and build the software around them, from Android apps to self-hosted servers.

- 🛡️ **Offensive & defensive security:** wireless security testing (only on networks I own), CTFs, write-ups and security tooling
- 🔌 **IoT & embedded:** custom ESP32 firmware in C++, SPI/I2C displays, UART audio modules, perfboard builds, FreeRTOS tasks, Wi-Fi and BLE
- 🖥️ **Infrastructure:** self-hosted Linux servers, Docker, Cloudflare Tunnel (no open ports), automated deploys and monitoring
- 📱 **Apps:** a paid Android app on Google Play, plus web products and client work
- 🎨 **Design:** every app, icon, device UI and graphic here is my work

📫 Open to **security, IoT and full-stack roles, internships and freelance work**. [Get in touch](https://sturdyknight.github.io/My-website/#contact).

<p align="center"><img width="480" src="assets/workbench.jpg" alt="Suraj Shankhpal&#39;s workbench: laptop, monitor and ESP32 boards being flashed" /><br><sub>Where it all gets built</sub></p>

## Featured work

### 🔌 ESP32 security multitool + Desk Buddy · *hardware + firmware*

<img align="right" width="260" src="assets/deskbuddy-bruce.jpg" alt="Suraj Shankhpal's handmade ESP32 board with a 1.8 inch TFT display, external antenna, DFPlayer audio module and three buttons on perfboard" />

A handheld I designed and soldered on perfboard: ESP32-WROOM, 1.8" ST7735 TFT, external 2.4 GHz antenna, nRF24 radio, DFPlayer Mini for audio and three buttons. It runs **my own fork of the [Bruce](https://github.com/pr3y/Bruce) security firmware**:

- **Wi-Fi, BLE and 2.4 GHz tools** for testing networks I own, with a web UI to control it from a phone
- **Fit a 3.9 MB firmware onto a 4 MB board:** added a minimal build profile that strips unused radio modules (−700 KB flash, +13 KB heap) and a custom board definition for the ST7735 display
- **Desk Buddy mode:** a pixel-art clock, live weather, and a now-playing screen synced from my phone with album art, plus MP3 playback from the DFPlayer controlled over UART
- Fixed real embedded bugs: lwIP crashes from object destruction order, watchdog resets from blocking HTTP, and fitting TLS-free networking into ~37 KB of free heap

`C++` `ESP32` `FreeRTOS` `PlatformIO` `TFT_eSPI` `Wi-Fi` `BLE` `nRF24` `UART` `SPI`

<br clear="right"/>

### 🪪 Cyber Badge · *wearable*

<img align="right" width="240" src="assets/cyber-badge.jpg" alt="Suraj Shankhpal holding his handmade Cyber Badge: ESP32-C3 with a TFT showing a photo and an OLED name card" />

A wearable badge on an ESP32-C3: animated clips on a TFT and a name card with a Pac-Man animation on an OLED. I also built a **Badge Studio** web app that turns GIFs and photos into firmware headers and flashes the badge in one click.

`ESP32-C3` `C++` `I2C OLED` `SPI TFT` `Node.js` `ffmpeg`

<br clear="right"/>

### 📶 Wi-Fi deauthentication tester · *security research*
An ESP32 tool for testing how my own access points handle 802.11 deauthentication frames. Hard-locked to a single SSID I own: it refuses to transmit if that network isn't found. Phone web UI plus on-device TFT menu. Worked around ESP32 Arduino core 4.0 blocking raw frame injection.

`ESP32` `802.11` `C++` `Wi-Fi security`

### 📱 [Wallycon](https://play.google.com/store/apps/details?id=com.suraj.wallycon) · *paid app on Google Play*
Wallpaper app with 550+ hand-curated 4K wallpapers, rated 5.0★. The catalogue updates itself: a scheduled pipeline finds trending wallpapers, validates the images, removes duplicates and publishes to a [JSON feed](https://github.com/SturdyKnight/walls-server) that the app reads, so there's no backend to pay for.

`Kotlin` `Android` `Material You` `GitHub API` `Automation`

### 🖥️ Self-hosted infrastructure
I run my production sites on my own Linux servers instead of paid hosting: Docker Compose stacks, Cloudflare Tunnel (no open ports), automated deploys and service monitoring across multiple machines.

`Linux` `Docker` `Cloudflare` `Caddy` `PM2` `CI/CD`

<details>
<summary><b>More projects</b></summary>

| Project | What it is | Stack |
|---|---|---|
| [Web-Stego](https://github.com/SturdyKnight/Web-Stego) | Hide and extract data in images on the web | Python |
| Now-Playing LCD | ESP32 + 16x2 I2C LCD that shows the song playing on my phone | C++ · ESP32 |
| Nook for Windows | Desktop widget that shows live AI-assistant session status, ported from macOS | C# · .NET |
| [Vibez](https://sturdyknight.github.io/My-website/vibez/vibez.html) | Minimal Material You icon pack | Android |
| CampusConnect | College community app with its own backend | React Native · Node.js |
| [Yojak](https://github.com/SturdyKnight/Yojak-The-smart-scheduler) | Smart scheduler | TypeScript |
| [Leads Generator](https://github.com/SturdyKnight/Leads-Generator-) | Lead generation tool | TypeScript |
| [Personal Finance Manager](https://github.com/SturdyKnight/Personal-Finance-Manager) | Tax calculator and finance manager | Java |

</details>

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=cpp,c,arduino,python,linux,bash,docker,cloudflare,nginx,kotlin,java,androidstudio,ts,js,react,nodejs,postgres,git,githubactions,figma&perline=11" alt="Tech stack: C++, C, Arduino, Python, Linux, Bash, Docker, Cloudflare, Nginx, Kotlin, Java, Android Studio, TypeScript, JavaScript, React, Node.js, PostgreSQL, Git, GitHub Actions, Figma" />
</p>

## GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=SturdyKnight&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true&bg_color=0b0a12&title_color=9580cf&icon_color=fbbf1a&text_color=c9c5d8" alt="Suraj Shankhpal's GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SturdyKnight&layout=compact&theme=tokyonight&hide_border=true&bg_color=0b0a12&title_color=9580cf&text_color=c9c5d8" alt="Top languages" />
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:fbbf1a,50:7ccbff,100:9580cf&height=100&section=footer" width="100%" alt="" />
