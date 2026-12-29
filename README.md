# Flåklypa Grand Prix (2000-2002) Preservation Project
Flåklypa Grand Prix Gullutgave (2002) Windows 11 installasjons guide.

Spillet i både original versjon (2000) og Gullutgaven (2002) kan [lastes ned med arkiv lenkene nedenfor!](#tilgang-til-spillet)

---

Digital preservation and compatibility project for the original PC releases of *Flåklypa Grand Prix* (2000-2002). (English: *Pinchcliffe Grand Prix*).

These games have not been commercially available for many years.

---

## Bevaring av norsk spillhistorie og digital kulturarv

Jeg hadde kjøpt 2000-2002 versjonen på GOG eller Steam med en gang, hvis det hadde vært tilgjengelig!

Spill som ikke lenger blir solgt burde alle bli offentlig arkivert etter en viss tid så de ikke blir tapt. Gi rettighetshaverne for eksempel 10år etter slutt for salg, da har de sjanse til å fikse det hvis de vil.

Norsk spillhistorie er del av kulturarven vår, og bør bevares for fremtidige generasjoner. Uten og være avhengig av frivillig arkivering, via f. eks Archive.org.

Så vidt jeg forstår så har det [siden 2018 vært avleveringsplikt for norske dataspill](https://www.pressfire.no/artikkel/uannonsert-lovendring-setter-norsk-spillhistorie-p-spill), for å bevare norsk digital kulturhistorie.

Nasjonalbiblioteket hadde [opptil 2025 kun arkivert 27 norske spill](https://www.nrk.no/kultur/dataspill-forsvinner-selv-om-nasjonalbiblioteket-plikter-a-bevare-dem-1.17156471), de selv sier at "loven sier spill skal bevares". Ingen av de 27 er tilgjengelige gjennom internet.

Bedre tilgjengelighet av gamle spill kunne også unngått at det kulturelle fotavtrykket til mange norske spill forsvinner, og skapt økt interesse for nyere utgivelser, som remaken "Flåklypa Grand Prix [2021](https://store.steampowered.com/app/1668080/Pinchcliffe_Grand_Prix)/[2025](https://store.steampowered.com/app/3352670/Pinchcliffe_Grand_Prix_Anniversary_Edition)". 

Interesse for offisielle nyutgivelser kan også vises ved å stemme på [GOG Dreamlist](https://www.gog.com/dreamlist/game/pinchcliffe-grand-prix-2000).

Håper Nasjonalbiblioteket endelig får gang på spill-arkivering de neste åra!

Edit: [Oppdatering fra en som jobber på Nasjonalbiblioteket](https://www.reddit.com/r/norge/comments/1ya4g2j/fl%C3%A5klypa_grand_prix_spillet_fyller_26_%C3%A5r_i_dag/19tkfwvjebmxt/).

---

### Tilgang til spillet
De originale spillene har aldri blitt utgitt digitalt og er ikke lenger kommersielt tilgjengelige. For å bevare vår kulturarv finnes det arkiverte kopier på Archive.org.

* [Gullutgave (2002)](https://archive.org/details/flaklypagullutgave) Guiden er for denne.
* [Originalen (2000)](https://archive.org/details/flaklypa-grand-prix-cracket) Guide følger med.
* [Andre arkiverte versjoner og nye opplastinger](https://archive.org/search?query=Fl%C3%A5klypa+Grand+Prix&and%5B%5D=mediatype%3A%22software%22)
* [Stem på GOG Dreamlist for nyutgivelse!](https://www.gog.com/dreamlist/game/pinchcliffe-grand-prix-2000)

Guider uten Windows: [Linux via Lutris](https://lutris.net/games/pinchcliffe-grand-prix/) - [Linux via Bottles - tjerandb](linux.md) - [Mac via Wine/Whisky - Hals](https://hals.app/blog/fgp-modern/)

### Installasjonsguide for windows 11: Flåklypa Grand Prix Gullutgave (2002)
1. Last ned [Gullutgaven](https://archive.org/details/flaklypagullutgave), eller finn fram den gamle CDen. [Bilde av hvordan å direkte nedlaste, og torrent alternativ](https://imgur.com/f6riOXe).
2. Monter CD-filene med [WinCDEmu](https://wincdemu.sysprogs.org/) (lettest) - Eller pakk dem ut med [Universal Extractor](https://github.com/bioruebe/uniextract2).
   * Installer i denne rekkefølgen:
   * FGPGULL1.mdf (CD1 Hvit)
   * FGPGULL2.mdf (CD2 Svart)
   * FGPGULL1.mdf (CD1 Hvit) igjen.
4. Oppdater med `FGPGOLD_UPD12.exe` - Inkludert i archive.org. - [FlåklypaFix](https://sites.google.com/view/flaklypafix/) har arkivert den siste oppdateringen til flere versjoner.
5. Erstatt `FGP.exe` i installasjonsmappen `C:\Program Files (x86)\Flåklypa Grand Prix` med [den moderne versjonen](https://github.com/Hawkling/Flaklypa_Grand_Prix_2000-2002_Preservation_Project/releases/tag/replacement-executable) - Samme fil er inkludert i archive.org "Crack" mappen.
>> Norsk windows: `C:\Programfiler (x86)\Flåklypa Grand Prix`

> Du kan prøve å spille nå, men **med nyere operativsystemer og skjermer er det er sterkt anbefalt med dgVoodoo2, for "Borderless windowed fullscreen" og høyere oppløsning.**
> 
> **Dette hindrer svart skjerm!**
5. [Last ned dgVoodoo2](https://github.com/dege-diosg/dgVoodoo2/releases).
6. [Kopier](https://imgur.com/eBncu96) `dgVoodooCpl.exe`, `dgVoodoo.conf` og alle filene fra `MS\x86` (inkl. `DDraw.dll`) til `C:\Program Files (x86)\Flåklypa Grand Prix` etter installasjonen, [legg sammen med den nye `FGP.exe`](https://imgur.com/wMl9SbR).
7. Åpne `dgVoodooCpl.exe` for innstilinger 
8. [**General**](https://imgur.com/RN7lggD): Scaling mode: *Keep aspect ratio* (4:3) eller *Unspecified*.
>  For 4:3: *Centered, keep aspect ratio*, og en resolution med samme høyde som skjermen.
> 
>  For 16:9: *Unspecified*, og skriv samme resolution som skjermen, da strekkes bilde.
> 
>>  Jeg har spilt mest på 16:9, men begge funker helt fint.

9. **[DirectX](https://imgur.com/BzplWw1):** Velg **resolution/oppløsning** og slå av "**dgVoodoo Watermark**".
>  
>   3840x2160 (4k) 16:9 blir til 2880x2160 for 4:3.
>  
>   2560×1440  16:9, blir til 1920x1440 for 4:3.
>  
>   1920×1080  16:9, blir til 1440×1080 for 4:3.
>
> Hvis du setter  resolution til det samme som skjermen din så strekker bilde seg over hele skjermen.
10. [**Høyreklikk**, velg "Show all sections of the configuration"](https://imgur.com/mnglcos)
11. **[GeneralExt](https://imgur.com/a/74R3CFy):** aktiver "**Borderless**", "**Fullscreen size**" og "**Fake**". Trykk apply.
> Lag en `FGP.exe` snarvei til skrivebordet.
> 
> Hvis spillet ikke starter, bruk Windows XP [kompatibilitetsmodus](https://imgur.com/pPUNzuL) på `FGP.exe`.

**Kos deg :)**

---

## Troubleshooting
* **Svart skjerm/Alt-Tab:** Uten dgVoodoo2 kjører spillet som "exclusive Fullscreen mode" i "low resolution", som kan gi flere problemer på moderne windows. Inkludert: svart skjerm i flere sekunder når spillet åpnes og lukkes, endringer i skjermoppsettet, feil farger når man tabber tilbake til spillet, og mer.
* **Flere skjermer:** Bruk dgVoodoo2 for å tvinge spillet inn i "borderless windowed mode".
* **Steam overlay/Controllers:** Hvis du legger til spillet som et "non-steam game" for å kunne bruke kontrollerkonfigurasjoner, vil kompatibilitetsinnstillingen for Windows XP føre til at `.exe`-filen kjøres som admin. Dette krever at **også Steam kjøres som admin** for at Overlay og kontroller skal registreres.
* **[PCGamingWiki](https://www.pcgamingwiki.com/wiki/Pinchcliffe_Grand_Prix)** - For andre problemer sjekk "glossary pages".

---

## Eksterne lenker
* [Wikipedia](https://no.wikipedia.org/wiki/Fl%C3%A5klypa_Grand_Prix_(PC-spill))
* [PCGamingWiki](https://www.pcgamingwiki.com/wiki/Pinchcliffe_Grand_Prix) - shortcuts, savegame location, cheats
* [FlåklypaFix](https://sites.google.com/view/flaklypafix/) - Kilde for offisielle oppdateringer - [Caprino.no arkiv alternativ](https://web.archive.org/web/20260000000000*/http://www.caprino.no/pages/oppdateringer.html)
* [Guide til å finne minigames](https://imgur.com/gallery/Hi9UwkT)
* [Arkivert Caprino.no](https://web.archive.org/web/*/http://www.caprino.no/pages/*)
* [Norsk Dub Wiki](https://norske-dubber.fandom.com/no/wiki/Fl%C3%A5klypa_Grand_Prix_(Spill))

### Andre prosjekter
* [Liste over PC Spill med norsk tale og skrift](https://www.reddit.com/r/norge/comments/1tctxoi/) (Project/Report form: [Link](https://docs.google.com/forms/d/e/1FAIpQLSf8JcEtqf-u4Zv1LU3e7uycHVuK311ZcRte9n_gU3zFocXjMg/viewform)) Blir nok lenge til jeg gjør dette skikkelig.
* [List of PC games with Norwegian support (English)](https://www.reddit.com/r/Norway/comments/1tcpetk/huge_list_of_video_games_available_in_norwegian/)
* [List of Norwegian-developed games](https://www.reddit.com/r/Norway/comments/1tbbiv4/saw_the_games_of_norway_event_decided_to_look_for/) (Including non-Norwegian language titles)
* [Steam Search Filters Proposal](https://steamcommunity.com/discussions/forum/10/571552997743547079/) ("No Language Required" initiative)

### Andres lister, inkluderer nedlastninger til andre gamle spill på norsk:
* [Norske Spill](https://docs.google.com/document/d/1z9JZP0HW1Kh00A8eoURWjbMuwGwXdgUcaTq5y7_s3_A/edit?usp=sharing)
* [Gamle dataspill på norsk](https://docs.google.com/document/d/1w7Gf6GdEWutyL1H9C-toqpUmqJSfMy4KxLsM73XrQNs/edit?usp=sharing)

---

## Håper å få arkivere
* Engelsk (Pinchcliffe Grand Prix)
* Dansk (Bjergkøbing Grand Prix)
* Svensk (Flåklypa Grand Prix)

---

## Credits and Contributions
Takk til mullemekk på Archive.org for den nåværende opplastingen av gullutgaven.

Takk til alle som hjelper å arkivere norske spill, eller gir ut info på nett!

---

## Legal Notice
*Flåklypa Grand Prix / Pinchcliffe Grand Prix* and related intellectual property remain the property of their respective rights holders.

This is an unofficial preservation project and is not affiliated with, endorsed by, or sponsored by any rights holder.

Users are responsible for ensuring they have the legal right to use any software referenced by this project.

The repository does **not include the original game, installation media, or copyrighted game assets.** Links to third-party sources are provided for preservation purposes only. Availability and legality of third-party sources may vary by jurisdiction.

## License
* **Documentation & Preservation:** Released under **[The Unlicense](https://unlicense.org/)**.
* **Third-party software and tools:** Remain subject to their respective licenses.
* **Replacement or modified executables:** Provided solely for interoperability and preservation purposes and are not affiliated with the original rights holders.
