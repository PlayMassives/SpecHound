<p align="center"><img src="logo.png" width="96" alt="SpecHound logo"></p>
<h1 align="center">SpecHound</h1>
<p align="center"><b>More than a task manager for Windows. Measure. Understand. Improve.</b></p>
<p align="center">
<a href="https://github.com/PlayMassives/SpecHound/releases"><b>Download the free test version</b></a> ·
<a href="https://spechound.ch/en.html">Website</a> ·
<a href="https://discord.gg/wbmraQ97bX">Discord</a> ·
<a href="#deutsch">Deutsch</a>
</p>

![SpecHound overview](overview.png)

SpecHound shows you what is going on in your Windows PC, explains it in plain words and checks whether your changes really helped.

## What it does

- **What is slowing your PC down?** All running programs with CPU, RAM and GPU, plus control over what starts with Windows.
- **Did it help?** The time machine remembers changes to drivers, Windows, BIOS and startup programs and compares before with after.
- **Why did it stutter?** Record while you play, press a key when it stutters and see the likely cause.
- **Is my PC healthy?** Drives, crashes, drivers and temperatures with a clear verdict.
- **Why does it lag?** Checks Wi-Fi, router and line.

| Processes | Time machine | Health |
| --- | --- | --- |
| ![Processes](processes.png) | ![Time machine](time-machine.png) | ![Health](health.png) |

The pictures show sample data.

## Try the test version

1. Open [Releases](https://github.com/PlayMassives/SpecHound/releases) and download `SpecHound-Tester-Setup-….exe`.
2. Run the setup. Windows may show a warning because the app is not signed yet. Only use the file from this page or from our Discord.
3. Let SpecHound start with Windows. The time machine needs about 8 days before it can say anything.

**Good to know**

- 64-bit Windows 10 or 11, developed and tested on Windows 11. English and German.
- CPU temperature and power need the signed [PawnIO](https://pawnio.eu/) driver, which the setup installs unless you untick it. Playing with a strict anti-cheat? Flip the “Anti-cheat” switch in the program and SpecHound runs without that driver.
- Needs administrator rights.
- The test version runs until about January 25, 2027.
- Your measurements stay on your PC. Details: [privacy notice](https://spechound.ch/privacy.html) and [how SpecHound measures](https://spechound.ch/how-it-works.html).

## Found a problem?

[Open an issue](https://github.com/PlayMassives/SpecHound/issues) and tell us:

- what you did and what happened
- your CPU, graphics card and Windows version
- a screenshot and the file `fehler.txt` from `%LOCALAPPDATA%\SpecHound`, if there is one

Issues are public, so please check that no private data is visible. You can also write to support@spechound.ch.

## Is it open source?

No. This page is for downloads, news and bug reports; the source code is not public. SpecHound uses open-source components such as LibreHardwareMonitor and Qt. Their licences are installed with the program.

---

<a name="deutsch"></a>
## Deutsch

SpecHound zeigt dir, was in deinem Windows-PC los ist, erklärt es verständlich und prüft, ob deine Änderungen wirklich etwas gebracht haben.

1. Unter [Releases](https://github.com/PlayMassives/SpecHound/releases) die Datei `SpecHound-Tester-Setup-….exe` herunterladen und starten.
2. Windows zeigt eventuell eine Warnung, weil das Programm noch nicht signiert ist. Nimm nur die Datei von dieser Seite oder von unserem Discord.
3. SpecHound mit Windows starten lassen. Die Zeitmaschine braucht etwa 8 Tage, bis sie etwas sagen kann.

Die Testversion ist gratis und läuft bis etwa 25. Januar 2027. Sie braucht Windows 10 oder 11 (64 Bit) und Administratorrechte. Für CPU-Temperatur und -Verbrauch installiert das Setup den signierten Treiber PawnIO, abwählbar. Spielst du mit strengem Anti-Cheat, schalte im Programm «Anti-Cheat» ein, dann läuft SpecHound ohne diesen Treiber.

Fehler gefunden? [Melde ihn hier](https://github.com/PlayMassives/SpecHound/issues), gerne auf Deutsch. Meldungen sind öffentlich, zeig also nichts Privates. Mehr auf [spechound.ch](https://spechound.ch/).

SpecHound is independent and not affiliated with Microsoft. Windows is a trademark of the Microsoft group of companies.
