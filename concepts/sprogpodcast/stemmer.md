# Sprogpodcast – naturlige stemmer

**Status:** Forberedende undersøgelse, 18. december 2026. Ingen stemmetjeneste eller stemme er valgt, og ingen lydprøver er endnu testet.

## Formål og afgrænsning

At finde en praktisk måde at tilføre naturligt lydende stemmer til en sprogpodcast. Stemmerne er ét element i den samlede podcastproduktion. Opgaven er at finde, afprøve og klargøre eksisterende stemmer og en anvendelig metode til at generere tale fra podcastens manuskript.

Der skal ikke udvikles et program, en selvstændig stemmemotor, en systemarkitektur eller særskilt driftsinfrastruktur. Pensum, lektionsplaner, manuskripter og den øvrige podcastproduktion er uden for dette arbejdsområdes ansvar.

## Faste krav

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
| [ElevenLabs](https://elevenlabs.io/pricing) | Gratis plan til talesyntese med begrænset månedligt forbrug. Den gratis plan er til privat, ikke-kommerciel brug og kræver kreditering ifølge [tjenestens vejledning](https://elevenlabs.io/text-to-speech). | Rækker kvoten til podcastens omfang, og kan en eksisterende produktionsfunktion benytte tjenesten uden manual drift eller ekstra betaling? |
| [Google Audio Overviews](https://support.google.com/gemininotebook/answer/16212820) | Kan generere samtaler og lydoversigter fra kildemateriale. | Kan den nødvendige kontrol over manuskript, stemmevalg og sproglig korrekthed opnås? Det er ikke dokumenteret, at metoden kan gengive et færdigt manuskript ordret eller indgå automatisk i produktionen. |
| [Google Cloud Text-to-Speech](https://cloud.google.com/text-to-speech/pricing) | Udvalgte stemmer har gratis forbrugskvoter, men tjenesten kræver aktivering af fakturering og kan opkræve betaling ved overskridelse. | Ikke kvalificeret under kravet om nul ekstra omkostninger. |

Tabellen er en foreløbig kildebaseret kortlægning, ikke en anbefaling eller en gennemført test. Ingen af mulighederne er verificeret som en løsning, der opfylder samtlige krav.

## Leverance til podcastproduktionen

- Udvalgte, afprøvede stemmer med tydelig beskrivelse af deres sproglige egenskaber.
- Korte sammenlignelige lydprøver.
- En konkret metode til at frembringe stemmerne fra manuskriptet i produktionen, uden nye programmer og uden ekstra omkostninger eller løbende manuel drift.
- Dokumentation af relevante forbrugsgrænser, rettigheder og kendte begrænsninger.

## Uafklaret

De konkrete sprog, stemmeroller, antal stemmer, forventede lydmængder og podcastens eksisterende produktionsmetode er ikke fastlagt i denne undersøgelse. De oplysninger danner grundlag for den endelige stemmetest og vurdering af produktionsmetoden. Der er ikke bestilt tjenester, oprettet konti eller implementeret software.
