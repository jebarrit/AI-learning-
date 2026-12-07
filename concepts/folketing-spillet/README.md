# Folketing-spillet

| Dokument | Oplysning |
| --- | --- |
| Dokument-ID | FT-PROJEKT-001 |
| Version | 0.2 |
| Status | Spilbar prototype |
| Klassifikation | Offentlig |
| Kildegrundlag | Folketingets Åbne Data |
| Bidrag | Dokumentation udarbejdet med AI-assistance |
| Dokumentationsmetode | [IP & Document Management v0.1](https://github.com/jebarrit/AI-learning-/blob/44b6c81a49b41abd6dd6fb3afb9b76d42dc3fc5f/ip-and-document-management/README.md) |

## Formål

Folketing-spillet er et koncept for et politisk spil til voksne, hvor offentlige oplysninger om folketingsmedlemmer og partier danner grundlag for historiske sammenligninger og fiktive politiske scenarier.

## Koncept

- **Politikermatch.** Spilleren tager stilling til politiske spørgsmål og ser, hvilke folketingsmedlemmer der ligger tættest på svarene ud fra deres registrerede stemmer.
- **Blindmatch.** Spørgsmålene besvares, før politikernes navne og partier afsløres.
- **Politisk strategispil.** Spilleren kan sammensætte hold og afprøve flertal og alliancer i fiktive scenarier. Politikernes egenskaber tager udgangspunkt i deres offentlige parlamentariske virke.
- **Partier.** Partitilhørsforhold indgår i profilerne. Ved historiske afstemninger er målet at vise partiet på afstemningstidspunktet.

## Spilbar prototype

[Spil Fantasy Folketing på dansk](https://fantasy-folketing-blind-match.exuberantdoor16.chatgpt.site). Den korte runde har 12 forslag, og den fulde runde har 23. De registrerede stemmer i datasættet omfatter 192 folketingsmedlemmer og stedfortrædere. Spillet viser politikernes navn og partitilhørsforhold efter stemmematchet eller efter valg af en anonym allieret.

Prototypebeskrivelsen er dateret 2026-11-25 og er ikke en selvstændig verifikation af spillets aktuelle drift.

## Kilder og metode

| Data | Kilde | Anvendelse |
| --- | --- | --- |
| Forslag og afstemninger | [Folketingets Åbne Data](https://www.ft.dk/dokumenter/aabne_data) | Udvalgte endelige afstemninger fra folketingssamlingen 2024–25. Hvert forslag i spillet linker til den officielle tekst og de registrerede stemmer. |
| Individuelle stemmer | [Folketingets afstemningsdata](https://oda.ft.dk/api/Stemme) | Stemmematchet sammenligner for, imod og hverken for eller imod. Fravær, manglende registreringer og oversprungne forslag udelades. Mindst fem sammenlignelige stemmer kræves. |
| Partitilhørsforhold | [Folketingets aktørrelationer](https://oda.ft.dk/api/Akt%C3%B8rAkt%C3%B8r) | Profilen bruger gruppemedlemskabet ved personens seneste afgivne stemme i det fulde sæt. For personer uden afgivne stemmer bruges senest registrerede fravær. |
| Politikerprofiler | [Folketingets aktørdata](https://oda.ft.dk/api/Akt%C3%B8r) | Biografierne bruges til at vise valgkredse og, hvor det er relevant, perioder som stedfortræder og ministerposter. |

Forslagsteksterne i spillet er korte danske resuméer. Koalitionsspillet bruger registrerede stemmer som udgangspunkt, mens mandater og indrømmelser følger spillets regler.

## Datagrænser

Historiske sammenligninger afhænger af datadækning, mandatperioder og partitilhørsforhold på afstemningstidspunktet. Prototypens beskrevne datasæt dækker udvalgte afstemninger fra folketingssamlingen 2024–25; en længere historisk dækning er ikke dokumenteret her.

En efterprøvelig matchmodel skelner mellem fravær, stemmeundladelse og manglende registrering. Simulerede valg og egenskaber er ikke faktiske parlamentariske resultater.

## Ændringshistorik

| Version | Dato | Ændring |
| --- | --- | --- |
| 0.1 | 2026-11-25 | Første offentlige projektbeskrivelse med koncept og åbne spørgsmål. |
| 0.1.1 | 2026-12-04 | Redaktionel præcisering af koncept og datagrænser. |
| 0.2 | 2026-12-07 | Beskriver den danske prototype, datakilder og matchmetode. |
