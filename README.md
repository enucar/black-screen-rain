# Black Screen Rain

**Rain sounds for sleep – a pitch-black screen, gentle rain, and now and then a distant thunderstorm.**

**▶ Try it: [enucar.github.io/black-screen-rain](https://enucar.github.io/black-screen-rain/)**

A tiny, free, open-source web page. Open it, press **F11**, and the screen turns completely black while realistic rain starts playing. Every sound is generated live in your browser with the Web Audio API – there are no audio files, no recordings and no third-party assets of any kind.

[Deutsch ↓](#deutsch)

## Features

- Realistic rain, synthesized in real time – light, medium or heavy
- "By the window" mode: the rain outside is muffled by the glass, the drops on the pane stay crisp
- Occasional thunder (distant or a full storm) with optional lightning flashes (off / soft / bright)
- Pitch-black fullscreen – the controls only appear when you move the mouse
- Sleep timer with a gentle one-minute fade-out
- Remembers your settings (stored only in your own browser)
- No ads, no tracking, no cookies, no dependencies, no build step – one HTML file that works offline

## Usage

1. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari). A double-click is enough.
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

## How the sound is made

- **Wash:** band-limited pink noise; slow random "gusts" change its loudness and brightness.
- **Patter:** thousands of tiny synthesized drop impacts (noise bursts through resonant filters, some with a small rising "bubble" tone), pre-rendered into seamless loops.
- **Drops on the glass:** individual drops scheduled live at random moments, each with its own pitch and stereo position – so they never repeat.
- **Thunder:** filtered pink and brown noise shaped by a randomly generated, rolling envelope. Close strikes begin with a sharp crack. The delay between flash and thunder follows the speed of sound (about 3 seconds per kilometre).
- A soft limiter at the end keeps everything from clipping.

## Photosensitivity

Lightning can produce flashes of light. Each strike has at most two flashes (well below three flashes per second), the default setting is "soft", and flashes can be turned off completely.

## Hosting

The live version runs on GitHub Pages straight from the `main` branch: <https://enucar.github.io/black-screen-rain/>. To host your own copy, fork the repository and enable **Settings → Pages → Deploy from a branch → `main` / root**.

## Contributing

Ideas, bug reports and pull requests are welcome. Please keep it a single, dependency-free file, and only add assets you made yourself or that are in the public domain (CC0).

## License

[MIT](LICENSE) – free to use, change and share.

---

<a id="deutsch"></a>

## Deutsch

**Regengeräusche zum Einschlafen – pechschwarzer Bildschirm, sanfter Regen und ab und zu ein Gewitter in der Ferne.**

**▶ Direkt ausprobieren: [enucar.github.io/black-screen-rain](https://enucar.github.io/black-screen-rain/)**

Eine kleine, kostenlose Open-Source-Webseite. Öffnen, **F11** drücken – der Bildschirm wird komplett schwarz und realistischer Regen setzt ein. Alle Geräusche werden live im Browser erzeugt (Web Audio API): keine Audiodateien, keine Aufnahmen, keine fremden Inhalte.

### Funktionen

- Realistischer Regen, live erzeugt – leicht, mittel oder stark
- „Am Fenster“: der Regen draußen klingt gedämpft, die Tropfen an der Scheibe bleiben klar
- Gelegentlicher Donner (fern oder richtiges Gewitter) mit optionalen Blitzen (aus / sanft / hell)
- Pechschwarzes Vollbild – die Steuerung erscheint nur, wenn man die Maus bewegt
- Schlaf-Timer mit sanftem Ausblenden über eine Minute
- Merkt sich die Einstellungen (nur lokal im eigenen Browser)
- Keine Werbung, kein Tracking, keine Cookies, keine Abhängigkeiten – eine einzige HTML-Datei, funktioniert offline

### Benutzung

1. `index.html` in einem modernen Browser öffnen (Doppelklick genügt).
2. **F11** drücken – oder auf **Regen starten** und dann **Vollbild** klicken.
3. Gut schlafen.

Tasten: **Leertaste** Start/Pause · **↑ / ↓** Lautstärke · **F** Vollbild · **Esc / F11** Vollbild beenden.

> Browser spielen erst Ton ab, nachdem man mit der Seite interagiert hat. Ist der Bildschirm schwarz, aber still: einmal irgendwo klicken.

Der Monitor darf nach einer Weile ausgehen – der Regen läuft weiter, solange der Computer nicht in den Ruhezustand geht.

### Lichtempfindlichkeit

Blitze erzeugen Lichtblitze. Pro Einschlag gibt es höchstens zwei Blitze (deutlich unter drei pro Sekunde), Standard ist „sanft“, und Blitze lassen sich ganz ausschalten.

### Lizenz

[MIT](LICENSE) – frei nutzbar, veränderbar und weitergebbar.
