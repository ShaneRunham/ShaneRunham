<picture><source media="(prefers-color-scheme: dark)" srcset="art/banner-dark.png"><img src="art/banner-light.png" alt="Shane Runham: TV apps, homelab, Discord bots" width="100%"></picture>

I build things for my own home: a self-hosted homelab, a custom smart-TV home screen and phone remote, a radio
station and a Discord bot that ties them together. I also run the house bot for a Roblox biker crew's Discord, where
I'm on staff. Everything runs on one PC under my TV and is all on GitHub, with every screen documented in each repo.

<p>
<a href="https://github.com/ShaneRunham/Homelab"><img src="https://img.shields.io/badge/Homelab-21262d?style=for-the-badge&logo=homeassistant&logoColor=3fb950" alt="Homelab"></a>
<a href="https://github.com/ShaneRunham/Hideout-Bot"><img src="https://img.shields.io/badge/Hideout_Bot-21262d?style=for-the-badge&logo=discord&logoColor=58a6ff" alt="Hideout Bot"></a>
<a href="https://github.com/ShaneRunham/Hideout-Home"><img src="https://img.shields.io/badge/Hideout_Home-21262d?style=for-the-badge&logo=lg&logoColor=ffa657" alt="Hideout Home"></a>
<a href="https://github.com/ShaneRunham/Hideout-Radio"><img src="https://img.shields.io/badge/Hideout_Radio-21262d?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZDJhOGZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+PHBhdGggZD0iTTQuOSAxNi4xQzEgMTIuMiAxIDUuOCA0LjkgMS45TTcuOCA0LjdhNi4xIDYuMSAwIDAgMC0uOCA3LjVNMTYuMiA0LjhjMiAyIDIuMyA1LjEuOCA3LjVNMTkuMSAxLjlhMTAgMTAgMCAwIDEgMCAxNC4xIi8+PGNpcmNsZSBjeD0iMTIiIGN5PSI5IiByPSIyIi8+PHBhdGggZD0iTTggMjJsNC0xMSA0IDExTTkuNSAxOGg1Ii8+PC9zdmc+" alt="Hideout Radio"></a>
<a href="https://github.com/ShaneRunham/DPGS-Bot"><img src="https://img.shields.io/badge/DPGS_Bot-21262d?style=for-the-badge&logo=roblox&logoColor=db61a2" alt="DPGS Bot"></a>
</p>

## Projects

<a href="https://github.com/ShaneRunham/Homelab"><picture><source media="(prefers-color-scheme: dark)" srcset="art/homelab-dark.png"><img src="art/homelab-light.png" alt="Homelab" width="100%"></picture></a>

Docker on Fedora: Home Assistant with my own dashboard and **Hideout Map** (the homelab drawn as a city), Jellyfin, an
offline voice assistant, my own Git server with CI, and nightly snapshots to a mirrored pair of drives. Its health is
a score of 0 to 5 stars that shows on every screen.

<img src="screens/hideout-panel/panel-tablet.jpg" alt="The Hideout panel on a tablet" width="72%"> <img src="screens/hideout-panel/panel-phone.jpg" alt="The Hideout panel on a phone" width="25%">

<img src="screens/hideout-panel/map-tablet.jpg" alt="Hideout Map on a tablet" width="72%"> <img src="screens/hideout-panel/map-phone.jpg" alt="Hideout Map on a phone" width="25%">

<img src="https://img.shields.io/badge/Docker-21262d?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/Home_Assistant-21262d?style=flat-square&logo=homeassistant&logoColor=white" alt="Home Assistant"> <img src="https://img.shields.io/badge/Fedora-21262d?style=flat-square&logo=fedora&logoColor=white" alt="Fedora"> <img src="https://img.shields.io/badge/Python-21262d?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Tailscale-21262d?style=flat-square&logo=tailscale&logoColor=white" alt="Tailscale">

<a href="https://github.com/ShaneRunham/Hideout-Bot"><picture><source media="(prefers-color-scheme: dark)" srcset="art/hideout-bot-dark.png"><img src="art/hideout-bot-light.png" alt="Hideout Bot" width="100%"></picture></a>

A Discord bot in Python. It keeps a live status card for the server, works out the health stars and hands alerts to
Home Assistant, posts "playing now" cards for friends on PlayStation and Switch, follows game news and plays Hideout
Radio in a voice channel.

<img src="screens/hideout-bot/status-card.jpg" alt="The live #status card" width="48%"> <img src="screens/hideout-bot/lost-them.jpg" alt="An alert card in #alerts" width="48%">

<img src="https://img.shields.io/badge/Python-21262d?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/discord.py-21262d?style=flat-square&logo=discord&logoColor=white" alt="discord.py">

<a href="https://github.com/ShaneRunham/Hideout-Home"><picture><source media="(prefers-color-scheme: dark)" srcset="art/hideout-home-dark.png"><img src="art/hideout-home-light.png" alt="Hideout Home" width="100%"></picture></a>

A Google TV-style home screen on my LG TV: a featured card for what I'm watching (it plays from Jellyfin), the next
match, the radio and the PS5, my apps, inputs and Continue watching, and on-screen cards over any app. **Hideout
Phone** is its remote: the same cards, a swipe pad, Ask, texting the TV, the devices, the radio and the health stars.

<img src="screens/hideout-home/home.jpg" alt="Hideout Home on the TV" width="100%">

<img src="screens/hideout-phone/home.jpg" alt="Hideout Phone" width="19%"> <img src="screens/hideout-phone/home-2.jpg" alt="The TV, Continue watching and the tools" width="19%"> <img src="screens/hideout-phone/remote.jpg" alt="Remote" width="19%"> <img src="screens/hideout-phone/watch.jpg" alt="Watch" width="19%"> <img src="screens/hideout-phone/radio.jpg" alt="Radio" width="19%">

<img src="https://img.shields.io/badge/JavaScript-21262d?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript"> <img src="https://img.shields.io/badge/LG_webOS-21262d?style=flat-square&logo=lg&logoColor=white" alt="LG webOS"> <img src="https://img.shields.io/badge/Python-21262d?style=flat-square&logo=python&logoColor=white" alt="Python">

<a href="https://github.com/ShaneRunham/Hideout-Radio"><picture><source media="(prefers-color-scheme: dark)" srcset="art/hideout-radio-dark.png"><img src="art/hideout-radio-light.png" alt="Hideout Radio" width="100%"></picture></a>

A 24/7 80s station on Liquidsoap: my own library shuffled, a block from an internet station every few songs, my
current favourites slotted in more often, every track loudness-matched, 6-second crossfades. It plays on the TV, the
phone, in Discord and anywhere on my network.

<picture><source media="(prefers-color-scheme: dark)" srcset="art/radio-now-dark.png"><img src="art/radio-now-light.png" alt="Hideout Radio now playing" width="100%"></picture>

<img src="https://img.shields.io/badge/Liquidsoap-21262d?style=flat-square" alt="Liquidsoap"> <img src="https://img.shields.io/badge/Python-21262d?style=flat-square&logo=python&logoColor=white" alt="Python">

<a href="https://github.com/ShaneRunham/DPGS-Bot"><picture><source media="(prefers-color-scheme: dark)" srcset="art/dpgs-bot-dark.png"><img src="art/dpgs-bot-light.png" alt="DPGS Bot" width="100%"></picture></a>

The house bot for a Roblox biker crew's Discord, where I'm on staff. It replaced four other bots. Members get a Rider
Licence when they join and earn levels from chat, voice and clips. They trade bikes, with both sides confirming and
trader ranks to earn. They call rides, enter giveaways and vote on suggestions. Staff get announcements, strikes, a
mod log, a spam trap, weekly backups and a security audit. It's all buttons and forms, with cards drawn in the
crew's colours.

<img src="screens/dpgs-bot/licence.png" alt="Rider Licence (demo rider)" width="32%"> <img src="screens/dpgs-bot/rank.png" alt="/rank card (demo rider)" width="32%"> <img src="screens/dpgs-bot/rider.png" alt="/rider profile (demo rider)" width="32%">

<img src="screens/dpgs-bot/trades.jpg" alt="Trades card" width="24%"> <img src="screens/dpgs-bot/rideouts.jpg" alt="Rideouts card" width="24%"> <img src="screens/dpgs-bot/arrivals.jpg" alt="Welcome card (names blurred)" width="24%"> <img src="screens/dpgs-bot/roles.jpg" alt="Ping roles card" width="24%">

<img src="https://img.shields.io/badge/Python-21262d?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/discord.py-21262d?style=flat-square&logo=discord&logoColor=white" alt="discord.py"> <img src="https://img.shields.io/badge/Pillow-21262d?style=flat-square" alt="Pillow">

---

<sub>Public repos are cleaned copies of my private ones, updated on every commit. The full history lives on my own
Forgejo server, which is why most green squares are private contributions.</sub>
