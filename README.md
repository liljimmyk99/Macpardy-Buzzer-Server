<p align="center">
  <img src="docs/images/hero.png" alt="Macpardy! Buzzer: three phones showing the team picker, a green BUZZ! button, and You're up! with a countdown" width="100%">
</p>

<p align="center">
  <a href="https://github.com/liljimmyk99/Macpardy-Buzzer-Server/actions/workflows/ci.yml"><img src="https://github.com/liljimmyk99/Macpardy-Buzzer-Server/actions/workflows/ci.yml/badge.svg?branch=master" alt="CI status"></a>
  <img src="https://img.shields.io/badge/Swift-6-F05138?logo=swift&logoColor=white" alt="Swift 6">
  <img src="https://img.shields.io/badge/runs%20on-macOS%20%7C%20Linux%20%7C%20Docker-060ce9" alt="Runs on macOS, Linux and Docker">
</p>

<p align="center">
  <a href="#a-game-from-the-players-phone">See it</a> ·
  <a href="#host-your-own">Host your own</a> ·
  <a href="docs/self-hosting.md">Setup guide</a> ·
  <a href="docs/development.md">Development</a>
</p>

Players scan a QR code, pick a team and hit the big green button. This is the buzzer behind
[Macpardy](https://github.com/liljimmyk99/Macpardy), a quiz show app for the Mac, and a server you
can host yourself so that friends at home or on mobile data can play too.

## A game, from the player's phone

<table>
  <tr>
    <td width="25%"><img src="docs/images/pin.png" alt="Phone asking for the six-character Game PIN"></td>
    <td width="25%"><img src="docs/images/teams.png" alt="Team picker with four teams, one already taken"></td>
    <td width="25%"><img src="docs/images/too-early.png" alt="Buzzer reading: Slow your horses bud, too early"></td>
    <td width="25%"><img src="docs/images/armed.png" alt="Green buzzer reading BUZZ!"></td>
  </tr>
  <tr valign="top">
    <td><b>Join.</b> Scan the QR code or type the Game PIN in any browser.</td>
    <td><b>Pick a team.</b> One phone per team, updated live.</td>
    <td><b>Wait for it.</b> Jump the gun and the buzzer lets you know.</td>
    <td><b>Buzz!</b> The host opens the buzzers and the race is on.</td>
  </tr>
  <tr>
    <td><img src="docs/images/first.png" alt="Phone reading You're up! with four seconds left to answer"></td>
    <td><img src="docs/images/answering.png" alt="Another phone showing that Quiz Khalifa is answering"></td>
    <td><img src="docs/images/wager.png" alt="Final wager screen with 2000 entered out of a maximum of 2400"></td>
    <td><img src="docs/images/answer.png" alt="Final answer screen with a saved answer"></td>
  </tr>
  <tr valign="top">
    <td><b>Answer.</b> First in gets a countdown.</td>
    <td><b>Follow along.</b> Everyone else sees who's answering.</td>
    <td><b>Wager.</b> Final bets are entered in secret, on the phone.</td>
    <td><b>Final answer.</b> Type it, and change it until the reveal.</td>
  </tr>
</table>

## What it does

- **Fair buzzing.** Buzzes within 75 ms of the first count as a tie, and the team with the lowest
  score gets it. A wrong answer locks that team out and reopens the buzzers for the rest.
- **Survives bad Wi-Fi.** A phone that drops reconnects and gets its team back. If the Mac drops,
  its room is held for 45 seconds so the game can carry on.
- **Many games at once.** One server runs up to 20 rooms of 24 phones by default, each with its own
  Game PIN.
- **Locked down.** Opening a room takes a secret host token, and wrong PINs and tokens are rate
  limited. Clues, answers and tokens never reach the log.
- **Easy to host.** Docker Compose starts the server along with Caddy, which sets up HTTPS for you.

## Do I need the server?

| Where are your players? | Use |
|---|---|
| On the same Wi-Fi as the Mac | Macpardy's built-in buzzer. It's the default and needs no setup |
| At home, on mobile data, or on Wi-Fi that keeps devices apart | This server |

## Host your own

You need a machine with Docker, ports 80 and 443 forwarded to it, and a domain name. A free
[DuckDNS](https://www.duckdns.org) name works.

```sh
git clone https://github.com/liljimmyk99/Macpardy-Buzzer-Server.git
cd Macpardy-Buzzer-Server
cp .env.example .env                      # then set MACPARDY_DOMAIN in it
openssl rand -hex 32 > deploy/host_token.txt
chmod 0444 deploy/host_token.txt          # the server runs as a non-root user
docker compose up -d
```

Then in Macpardy, open **Settings > Buzzers**, choose **External server**, and enter
`https://<your domain>` and the token from `deploy/host_token.txt`. The next game you start gets its
Game PIN and QR code from your server.

The [setup guide](docs/self-hosting.md) covers DuckDNS, port forwarding, every setting, security
and troubleshooting.

## How it works

```mermaid
flowchart LR
    P["Players' phones"] -- "https / wss" --> C["Caddy<br>(HTTPS)"]
    M["Mac running Macpardy<br>(the host)"] -- "wss + host token" --> C
    C --> S["Buzzer server<br>(rooms by Game PIN)"]
```

The Mac opens a room and the server replies with a Game PIN. Phones join that room, the server
decides who buzzed first, and the Mac runs the game. The rules live in one Swift library,
`BuzzerCore`, shared by the Mac app and this server.

## Documentation

- [Self-hosting](docs/self-hosting.md): setup, configuration, security, updating, troubleshooting
- [Development](docs/development.md): building, testing, package layout, releasing
- [Buzzer protocol](https://github.com/liljimmyk99/Macpardy/blob/master/docs/buzzer-protocol.md#self-hosted-server): the messages between phones, server and Mac

## License

Free for noncommercial use under the [PolyForm Noncommercial License 1.0.0](LICENSE). Host it, change
it and share it for your own game nights, school or charity. For commercial use, please
[ask first](https://github.com/liljimmyk99/Macpardy-Buzzer-Server/issues).
