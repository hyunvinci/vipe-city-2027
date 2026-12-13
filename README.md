# VIPE CITY COMM

**English** | [한국어](README_KO.md)

A mobile-only chat UI for a fictional crew in a neon beach town. It is built with plain HTML and CSS: no framework, no build step, no backend.

## Motivation

What would a gangster crew's community chat look like? Late-night plans, drop points, car pics, "PD is crawling", and someone's mom asking you to call back.

The mood and color style are inspired by **GTA VI**: sunset skies, hot pink and teal neon, palm trees and Art Deco streets.

> [!IMPORTANT]
> This is **not** a copy of official GTA code or assets. The look was created only from hand-picked color codes and generated images, with no files taken from the game, its trailers or its websites.
> This is an unofficial personal project, not affiliated with or endorsed by Rockstar Games or Take-Two Interactive.

## Handmade code

**Code jobs all done by my hands. not using AI at all.**

## Screens

The app is designed for phones. The screenshots below were captured at 390 × 844.

### Entry

| Splash | Log in |
|:---:|:---:|
| <img src="docs/screenshots/splash.jpg" width="300" alt="Splash screen with the VIPE CITY COMM title and a crown over a beach sunset"> | <img src="docs/screenshots/login.jpg" width="300" alt="Login screen with the neon VIPE CHAT title and a frosted glass form"> |
| A full-screen title card that fades out after 2 seconds, on the way into the Friends screen. | Neon "VIPE CHAT" logo, key art, and a frosted glass "Log in to the crew" panel. |

The login is a mock: the button opens the Friends screen without checking anything. The form uses `GET`, so whatever you type shows up in the URL. Do not enter a real password.

### Crew and conversations

| Friends & Crews | Chats |
|:---:|:---:|
| <img src="docs/screenshots/friends.jpg" width="300" alt="Friends screen with profile, filter chips and online friends"> | <img src="docs/screenshots/chats.jpg" width="300" alt="Chat list with active contacts and unread badges"> |
| Your profile, filter chips, pending requests, and who is online and where. Chat and call buttons glow like neon tubes. | A side-scrolling row of active contacts, then conversations with time and unread count. |

| Chat room | Chat room, scrolled down |
|:---:|:---:|
| <img src="docs/screenshots/chat.jpg" width="300" alt="Chat with Mikari showing messages and a photo of a muscle car"> | <img src="docs/screenshots/chat-bottom.jpg" width="300" alt="Chat replies in pink bubbles and a typing indicator"> |
| Fixed header with the contact's status, text and photo messages over a dimmed city background. | Your replies appear in orange-to-pink bubbles. Animated dots show "Mikari is typing...". |

### Discover and settings

| Find | More | Settings |
|:---:|:---:|:---:|
| <img src="docs/screenshots/find.jpg" width="240" alt="Find screen with ways to add friends and an open chat card"> | <img src="docs/screenshots/more.jpg" width="240" alt="More screen with profile, shortcuts and suggestions"> | <img src="docs/screenshots/settings.jpg" width="240" alt="Settings screen with notices, lab and version"> |
| Add friends by QR code, contacts, ID or invite, and browse open chats. | Profile, shortcuts, and crew-flavored suggestions. | Notices, "Vipe City Lab 2027" and the app version. |

## On a PC

There is no desktop layout, on purpose. A wide screen shows only the cover art and one message, telling you to open the page on your phone.

<img src="docs/screenshots/desktop.jpg" alt="Desktop view: VIPE CITY COMM neon sign cover with the message 'Bro, your screen is too big.'">

*Captured at 1920 × 1080 (16:9).*

The cover appears when the window is both **wider than 645px** and in **landscape** orientation. A phone held sideways usually meets both conditions, so keep it upright.

## Color palette

Defined in [`assets/css/variables.css`](assets/css/variables.css).

| Color | Hex | Variable | Typical use |
|---|---|---|---|
| Hot pink | `#EF559D` | `--hot-pink` | Titles, active chips, neon glow |
| Neon teal | `#42C3D6` | `--neon-teal` | Header icons, PC message |
| Light blue | `#58A8CD` | `--light-blue` | Logo, "online friends" heading |
| Sunset orange | `#EE7464` | `--orange` | Address line, links, message gradient |
| Night purple | `#1B1A3A` | `--purple` | Panels and incoming bubbles |
| Deep purple | `#0E0A1F` | `--dark-purple` | App background |
| Dark teal | `#112C41` | `--dark-teal` | Background corner glow |

## Built with

- HTML5 and CSS3 (custom properties, Flexbox, keyframe animations, `backdrop-filter`)
- [Font Awesome](https://fontawesome.com/) icons
- [Google Fonts](https://fonts.google.com/): MuseoModerno and Roboto

## Run it locally

```bash
git clone https://github.com/hyunvinci/vipe-city-2027.git
cd vipe-city-2027
python3 -m http.server 8000
```

Open <http://localhost:8000>, then turn on your browser's device toolbar (in Chrome DevTools, `Cmd+Shift+M` or `Ctrl+Shift+M`) and pick a phone size. Icons and fonts load from the internet.

## Project structure

```text
.
├── index.html       # Log in
├── friends.html     # Splash + Friends & Crews
├── chats.html       # Chat list
├── chat.html        # Chat room
├── find.html        # Find
├── more.html        # More
├── settings.html    # Settings
├── README_KO.md     # Korean README
├── assets/
│   ├── css/         # styles.css, variables.css, components/, screens/
│   └── images/      # Backgrounds, profiles, chat photos
└── docs/
    └── screenshots/ # Images used in this README
```

## Status

A UI/UX prototype. All people, messages and numbers are static sample content, and most buttons do nothing yet.
