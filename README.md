# Black Screen Rain

**Rain sounds for sleep – a pitch-black screen, real rain and thunder rolling in the distance.**

**▶ Try it: [enucar.github.io/black-screen-rain](https://enucar.github.io/black-screen-rain/)**

A tiny, free, open-source web page. Open it, press **F11**, and the screen turns completely black while real recordings of summer thunderstorms start playing. Now and then the screen lights up with a lightning flash – timed to the thunder in the recording.

[Deutsch ↓](#deutsch)

## Features

- Two real recordings: **Summer rain** (a warm summer night downpour with occasional thunder) and **Thunderstorm** (heavy rain with rolling thunder)
- Lightning flashes in sync with the thunder – soft, bright or off
- Seamless loop: the recording cross-fades into itself, so you never hear a jump
- Pitch-black fullscreen – the controls only appear when you move the mouse
- Sleep timer with a gentle one-minute fade-out
- Remembers your settings (stored only in your own browser)
- No ads, no tracking, no cookies, no dependencies, no build step – works offline

## Usage

1. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari). A double-click is enough – keep the `audio` folder next to it.
2. Press **F11** – or click **Start rain** and then **Fullscreen**.
3. Sleep well.

| Key         | Action           |
|-------------|------------------|
| Space       | Play / pause     |
| ↑ / ↓       | Volume           |
| F           | Fullscreen       |
| Esc / F11   | Leave fullscreen |

> Browsers only allow sound after you have interacted with a page. If the screen is black but silent, click once anywhere.

Your monitor may switch off after a while – that is fine, the rain keeps playing as long as the computer does not go to sleep.

## How it works

- The recordings play through two audio players that cross-fade, so the loop never jumps. Parts with unwanted sounds (a passing siren) are skipped.
- The thunder in each recording was located in advance by analysing its low-frequency energy. The lightning flash appears shortly before each thunder – about a second before a close strike, a few seconds before distant rumbling, just like in a real storm.

## Sounds

Both recordings are in the public domain (CC0) and come from [Freesound.org](https://freesound.org). Many thanks to the recordists:

- `audio/summer-rain.mp3` – [“thundery summer rain 02”](https://freesound.org/people/klaard/sounds/868977/) by **klaard** (CC0)
- `audio/thunderstorm.mp3` – [“210828 Thunder, rolling, starts to rain heavy, urban, TORONTO 8pm”](https://freesound.org/people/TRP/sounds/585152/) by **TRP** (CC0)

## Photosensitivity

Lightning produces flashes of light. Each strike has at most two flashes (well below three flashes per second), the default setting is "soft", and flashes can be turned off completely.

## Hosting

The live version runs on GitHub Pages straight from the `main` branch: <https://enucar.github.io/black-screen-rain/>. To host your own copy, fork the repository and enable **Settings → Pages → Deploy from a branch → `main` / root**.

## Contributing

Ideas, bug reports and pull requests are welcome. Please keep it dependency-free, and only add sounds or images you made yourself or that are in the public domain (CC0).

## License

Code: [MIT](LICENSE) – free to use, change and share. Recordings: CC0 (public domain), see [Sounds](#sounds).

---

<a id="deutsch"></a>

## Deutsch

**Regengeräusche zum Einschlafen – pechschwarzer Bildschirm, echter Regen und Donnergrollen in der Ferne.**

**▶ Direkt ausprobieren: [enucar.github.io/black-screen-rain](https://enucar.github.io/black-screen-rain/)**

Eine kleine, kostenlose Open-Source-Webseite. Öffnen, **F11** drücken – der Bildschirm wird komplett schwarz und echte Aufnahmen von Sommergewittern setzen ein. Ab und zu leuchtet ein Blitz auf – passend zum Donner in der Aufnahme.

### Funktionen

- Zwei echte Aufnahmen: **Sommerregen** (warmer Sommer-Nachtregen mit gelegentlichem Donner) und **Gewitter** (Starkregen mit rollendem Donner)
- Blitze passend zum Donner – sanft, hell oder aus
- Nahtlose Schleife: Die Aufnahme blendet weich in sich selbst über, man hört keinen Sprung
- Pechschwarzes Vollbild – die Steuerung erscheint nur, wenn man die Maus bewegt
- Schlaf-Timer mit sanftem Ausblenden über eine Minute
- Merkt sich die Einstellungen (nur lokal im eigenen Browser)
- Keine Werbung, kein Tracking, keine Cookies, keine Abhängigkeiten – funktioniert offline

### Benutzung

1. `index.html` in einem modernen Browser öffnen (Doppelklick genügt – der Ordner `audio` muss daneben liegen).
2. **F11** drücken – oder auf **Regen starten** und dann **Vollbild** klicken.
3. Gut schlafen.

Tasten: **Leertaste** Start/Pause · **↑ / ↓** Lautstärke · **F** Vollbild · **Esc / F11** Vollbild beenden.

> Browser spielen erst Ton ab, nachdem man mit der Seite interagiert hat. Ist der Bildschirm schwarz, aber still: einmal irgendwo klicken.

Der Monitor darf nach einer Weile ausgehen – der Regen läuft weiter, solange der Computer nicht in den Ruhezustand geht.

### Geräusche

Beide Aufnahmen sind gemeinfrei (CC0) und stammen von [Freesound.org](https://freesound.org): [„thundery summer rain 02“](https://freesound.org/people/klaard/sounds/868977/) von **klaard** und [„210828 Thunder, rolling, starts to rain heavy“](https://freesound.org/people/TRP/sounds/585152/) von **TRP**. Vielen Dank!

### Lichtempfindlichkeit

Blitze erzeugen Lichtblitze. Pro Einschlag gibt es höchstens zwei Blitze (deutlich unter drei pro Sekunde), Standard ist „sanft“, und Blitze lassen sich ganz ausschalten.

### Lizenz

Code: [MIT](LICENSE) – frei nutzbar, veränderbar und weitergebbar. Aufnahmen: CC0 (gemeinfrei).
