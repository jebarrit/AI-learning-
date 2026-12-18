# Sprogpodcast – naturlige stemmer

**Status:** Forberedende undersøgelse, 18. december 2026. En kort dansk lydprøve er genereret med AI Voice Generator, men dens kvalitet er ikke valideret. Tjenesten er fravalgt på kapacitet. Ingen endelig stemmeløsning er valgt.

## Formål og afgrænsning

At finde en praktisk måde at tilføre naturligt lydende stemmer til en sprogpodcast. Stemmerne er ét element i den samlede podcastproduktion. Opgaven er at finde, afprøve og klargøre eksisterende stemmer og en anvendelig metode til at generere tale fra podcastens manuskript.

Der skal ikke udvikles et program, en selvstændig stemmemotor, en systemarkitektur eller særskilt driftsinfrastruktur. Pensum, lektionsplaner, manuskripter og den øvrige podcastproduktion er uden for dette arbejdsområdes ansvar.

## Faste krav

- Produktionsomfang: 100 timers podcastlyd. En stemmeløsning skal være praktisk anvendelig i denne størrelsesorden, ikke blot til få minutters demonstration.
- Ingen økonomisk omkostning: ingen ekstra betaling for talesyntese, abonnement, API-forbrug eller drift. Gratis kvoter skal vurderes i forhold til det reelle produktionsbehov; en løsning med risiko for automatisk betaling opfylder ikke kravet uden afklaring.
- Ingen løbende manuel drift. Brug af stemmerne skal kunne indgå i den eksisterende produktion uden gentagne manuelle trin, betalingssituationer eller vedligeholdelse fra brugerens side. Det er ikke tilstrækkeligt blot at identificere et gratis værktøj med en manuel webgrænseflade.
- Ingen egen softwareudvikling. Undersøg eksisterende værktøjer og funktioner, ikke udvikling af nye tekniske systemer.
- Naturlig, tydelig og sprogligt korrekt tale egnet til sprogindlæring. Stemmerne skal vurderes i de relevante sprog, ikke blot på en engelsksproget demonstration.

## Praktisk plan

1. Find eksisterende gratis muligheder for at generere naturlig tale fra en tekst.
2. Afprøv de relevante muligheder med den samme korte testtekst. Vurder især udtale, accent, rytme, intonation, tempo og naturlighed.
3. Udvælg de egnede stemmer og dokumenter deres karakteristika, så produktionen kan anvende dem konsekvent.
4. Afklar den konkrete, allerede tilgængelige metode til at tilføre tale til podcastproduktionen uden egen programmering, yderligere omkostninger eller løbende manuel betjening.

En mulighed er først kvalificeret, når både lydkvalitet, anvendelsesrettigheder, gratis produktionskapacitet og praktisk anvendelse i produktionen er afklaret.

## Indledende undersøgelse

| Mulighed | Dokumenteret forhold | Åbent spørgsmål |
| --- | --- | --- |
| [ElevenLabs](https://elevenlabs.io/pricing) | Gratis plan til talesyntese med begrænset månedligt forbrug. Den gratis plan er til privat, ikke-kommerciel brug og kræver kreditering ifølge [tjenestens vejledning](https://elevenlabs.io/text-to-speech). | Den begrænsede kvote gør tjenesten uegnet til 100 timers tale inden for en almindelig produktionsperiode. |
| [Google Audio Overviews](https://support.google.com/gemininotebook/answer/16212820) | Kan generere samtaler og lydoversigter fra kildemateriale. | Kan den nødvendige kontrol over manuskript, stemmevalg og sproglig korrekthed opnås? Det er ikke dokumenteret, at metoden kan gengive et færdigt manuskript ordret eller indgå automatisk i produktionen. |
| [Google Cloud Text-to-Speech](https://cloud.google.com/text-to-speech/pricing) | Udvalgte stemmer har gratis forbrugskvoter, men tjenesten kræver aktivering af fakturering og kan opkræve betaling ved overskridelse. | Ikke kvalificeret under kravet om nul ekstra omkostninger. |

Tabellen er en foreløbig kildebaseret kortlægning. Ingen af mulighederne er verificeret som en løsning, der opfylder samtlige krav.

## Kapacitetsafklaring: 100 timer

[AI Voice Generator / AI Doc Maker](https://www.aidocmaker.com/pricing) blev afprøvet med en kort dansk tekst. Selve genereringen fungerede. Leverandørens gratis plan angiver 30.000 tegn eller cirka 30 minutters lyd pr. måned. Hvis alle 100 timers tale skal genereres, svarer det til cirka 200 månedskvoter. Tjenesten er derfor fravalgt; der er ikke tegnet et betalt abonnement.

### Næste kandidat

[Piper](https://github.com/OHF-Voice/piper1-gpl) er en eksisterende open source-talesyntesemotor, der kan afvikles lokalt og generere lydfiler uden en betalt talesyntesetjeneste eller en egenudviklet applikation. Den eksisterende [kommandolinjefunktion](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/CLI.md) kan bruges direkte i en produktion. Der findes blandt andet en [dansk stemmemodel](https://huggingface.co/rhasspy/piper-voices/blob/main/da/da_DK/talesyntese/medium/MODEL_CARD).

Piper er ikke afprøvet i denne undersøgelse; den konkrete naturlighed, relevante sprog, beregningstid, eksisterende afviklingskapacitet og adgang til automatisk generering skal verificeres. Ingen forbrugsbetaling betyder ikke, at hardware og strøm nødvendigvis er omkostningsfri. Der må ikke etableres en betalt infrastruktur.

## Leverance til podcastproduktionen

- Udvalgte, afprøvede stemmer med tydelig beskrivelse af deres sproglige egenskaber.
- Korte sammenlignelige lydprøver.
- En konkret metode til at frembringe stemmerne fra manuskriptet i produktionen, uden nye programmer og uden ekstra omkostninger eller løbende manuel drift.
- Dokumentation af relevante forbrugsgrænser, rettigheder og kendte begrænsninger.

## Uafklaret

Det samlede podcastomfang er fastlagt til 100 timer. De konkrete sprog, stemmeroller, antal stemmer, andelen af genereret tale og podcastens eksisterende produktionsmetode er ikke fastlagt i denne undersøgelse. De oplysninger danner grundlag for den endelige stemmetest og vurdering af produktionsmetoden. Der er ikke bestilt betalte tjenester eller implementeret software.
