Designsystemet bidrar til å oppfylle xx av de 48 kravene som er inkludert i forskriften. Mange av kravene som går igjen som brudd i tilgjengelighetserklæringene vil Designsystemet oppfylle helt eller delvis. Enten gjennom komponentene eller gjennom retningslinjer og verktøy. Det er fortsatt mye man må sette opp selv. Har man ikke fokus på UU vil ikke produktet bli tilgjengelig, selv om komponentene er det. Men Designsystemet gjør jobben mye enklere og raskere.

-----

## Krav Designsystemet bidrar til å oppfylle helt eller delvis

**1.1.1 Ikke-tekstlig innhold (Nivå A)**
- Designsystemet kjem til å tilby ein artikkel på korleis du skriv gode `alt`-tekstar.
- Kodeeksempel som fell innafor dette kravet ved bruk av ikon, viser korrekt kode ved bruk av `aria-hidden` og `aria-label`.

**1.2.1 Bare lyd og bare video (forhåndsinnspilt) (Nivå A)**\
Ikkje relevant.

**1.2.2 Teksting (forhåndsinnspilt) (Nivå A)**\
Ikkje relevant.

**1.2.5 Synstolking (forhåndsinnspilt) (Nivå AA)**\
Ikkje relevant.

**1.3.1 Informasjon og relasjoner (Nivå A)**
- Designsystemet bruker riktig semantisk HTML i alle komponenter
- Skjema- og interaksjonskomponenter er bygget med korrekte relasjoner
- Designsystemet gir veiledning og retningslinjer for riktig bruk av ulike komponenter

**1.3.2 Meningsfylt rekkefølge (Nivå A)**\
Designsystemet sikrer meningsfull rekkefølge i komponenter som har en innebygd struktur (f.eks `Pagination` og `ToggleGroup`), men du må selv sørge for at den overordnede rekkefølgen i grensesnittet ditt også er logisk og forståelig når du setter sammen komponentene.

**1.3.3 Sensoriske egenskaper (Nivå A)**\
Ivaretatt på Designsystemets komponentar isolert sett. Konsument må sjølv passe på at kravet blir oppfyllt i sin heilheit.

**1.3.4 Visningsretning (Nivå AA)**\
Ikkje relevant. Konsument må sjølv passe på at kravet blir oppfyllt i sin heilheit.

**1.3.5 Identifiser formål med inndata (Nivå AA)**\
Ikke løst gjennom komponentene våre i seg selv, men vi vil opplyse om dette i retningslinjene for relevante komponenter.

**1.4.1 Bruk av farge (Nivå A)**\
Ivaretatt på Designsystemets komponentar isolert sett. Konsument må sjølv passe på at kravet blir oppfyllt i sin heilheit.
Me tilbyr eit fargesystem som har ein fargeskala med kontrastgodkjente fargar, så lenge konsument bruker desse korrekt.

**1.4.3 Kontrast (minimum, Nivå AA) og 1.4.11 Kontrast for ikke tekstlig innhold (Nivå AA)**\
Ivaretatt på Designsystemets komponentar isolert sett. Konsument må sjølv passe på at kravet blir oppfyllt i sin heilheit.

**1.4.4 Endring av tekststørrelse (Nivå AA)**\
TBD

**1.4.5 Bilder av tekst (Nivå AA)**\
TBD

**1.4.10 Dynamisk tilpasning (Reflow) (Nivå AA)**\
TBD

**1.4.11 Kontrast for ikke-tekstlig innhold (Nivå AA)**\
TBD

**1.4.12 Tekstavstand (Nivå AA)**\
TBD

**1.4.13 Pekerfølsomt innhold eller innhold ved tastaturfokus (Nivå AA)**\
TBD

**2.1.1 Tastatur (Nivå A) + 2.1.2 Ingen tastaturfelle (Nivå A)**\
All funksjonalitet bygget på komponenter er mulig å nå ved hjelp av tastatur. På komponenter som ikke er basert på native HTML legger vi til rette for å følge spesifisering gjort av W3C for tastaturnavigasjon. [W3C Patterns](https://www.w3.org/WAI/ARIA/apg/patterns/)

**2.1.4 Hurtigtaster som består av ett tegn (Nivå A)**\
TBD

**2.2.1 Justerbar hastighet (Nivå A)**\
TBD

**2.4.1 Hoppe over blokker (Nivå A)**\
Vi har laget en egen komponent som vil bruke fokusvisningen vår slik at knappen blir tydelig også visuelt. 

**2.4.2 Sidetitler (Nivå A)**\
TBD

**2.4.3 Fokusrekkefølge (Nivå A)**\
Rekkefølgen inne i våre komponenter tester vi for å sikre at rekkefølgen blir riktig.

**2.4.4 Formål med lenke (i kontekst, Nivå A)**\
Det vil være fornuftig for oss å legge inn info om dette i retningslinjene til lenke komponenten.

**2.4.5 Flere måter å navigere på (Nivå AA)**\
TBD

**2.4.6 Overskrifter og ledetekster (Nivå AA)**\
Siden vi skal tilby mange skjemakomponenter bør vi nok vurdere å lenke til retningslinjer for gode ledetekster. Enten skrive en artikkel om dette eller lenke til UUTilsynets guider.

**2.4.7 Synlig fokus (Nivå AA)**\
Vi har samarbeidet med Brreg om å lage en fokusvisning som skal ha god synlighet uavhengig av bakgrunn. Den består også [2.4.13:Focus Appearance (Level AAA) ](https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance.html) Som kan komme i WCAG 2.2.

**2.5.1 Pekerbevegelser (Nivå A)**\
TBD

**2.5.2 Pekeravbrytelse (Nivå A)**\
TBD

**2.5.3 Ledetekst i navn (Nivå A)**\
TBD

**2.5.4 Bevegelsesaktivering (Nivå A)**\
TBD

**3.1.1 Språk på siden (Nivå A)**\
TBD

**3.1.2 Språk på deler av innhold (Nivå AA)**\
TBD

**3.2.1 Fokus (Nivå A)**\
TBD

**3.2.2 Inndata (Nivå A)**\
TBD

**3.2.3 Konsekvent navigering (Nivå AA)**\
TBD

**3.2.4 Konsekvent identifikasjon (Nivå A)**\
TBD

**3.3.1 Identifikasjon av feil (Nivå A)**\
Relevante komponenter har feilmelding innebygget i komponenten. Hvordan det kan løses i en større skjemasammenheng burde være en del av dokumentasjonen/guidelines

**3.3.2 Ledetekster eller instruksjoner (Nivå A)**\
Ledetekster er en del av våre skjemakomponenter og vises direkte over feltet.

**3.3.3 Forslag ved feil (Nivå AA)**\
Naturlig del av mønster for feilmeldinger i skjema eller henvisning til UUTilsynets informasjon om dette.

**3.3.4 Forhindring av feil (juridiske feil, økonomiske feil, datafeil) (Nivå AA)**\
TBD

**4.1.1 Parsing (oppdeling) (Nivå A)**\
Kravet er foreslått tatt ut av WCAG 2.2. [Les mer om det på UUtilsynet](https://www.uutilsynet.no/fremtidig-regelverk/status-nyere-versjoner-av-wcag/1868#:~:text=Suksesskriterium%204.1.1%20Parsing%20(oppdeling)%20er%20ikke%20med%20i%20WCAG%202.2).\
TBD

**4.1.2 Navn, rolle, verdi (Nivå A)**\
Alle våre komponenter har navn og rolle bestemt i koden. Der det er mulig bruker vi standard HTML, ellers bruker vi Aria for å beskrive komponentene i henhold til dokumentasjonen.

**4.1.3 Statusbeskjeder (Nivå AA)**\
TBD

## animasjon // Vurder å flytt denne opp som et krav hvor designsystemet hjelper
Vi har lite animasjon, men vi har noe. For eksempel våre loadere er animert og details (trekkspill) har en animasjon når de åpnes/lukkes. Vi bruker `prefers-reduced-motion` som er beskrevet som teknikker i WCAG 2.2 kravet [Animation from Interactions (Level AAA) ](https://www.w3.org/WAI/WCAG21/Understanding/animation-from-interactions.html) Det er også en uklarhet / diskusjon internasjonalt hvordan denne teknikken berører kravet 2.2.2 Pause, stopp, skjul (Nivå A) [Eksempel på WCAGs Github](https://github.com/w3c/wcag/issues/4319). Vi forholder oss til tolkningen til UUTilsynet som ikke åpner for at denne teknikken er god nok for 2.2.2. Men det er uansett en funksjon utviklere og designere burde bli bedre kjent med. At animasjoner vi lager respekterer valget brukeren har tatt på sitt operativsystem er en fordel. Vi bruker det i våre komponenter og forklarer det i dokumentasjonen vår. Denne teknikken kan kombineres med for eksempel knapper i grensesnittet for å skru av animasjoner slik at man både respekterer brukerens innstillinger og samtidig gir mulighet til å skru det av eksplisitt om man ikke kjenner til denne innstillingen. Vi har for eksempel løst det slik på vår landingsside. 


-----

## Krav Designsystemet ikke berører 



- 1.4.2 Styring av lyd (Nivå A)

- 2.2.2 Pause, stopp, skjul (Nivå A)
- 2.3.1 Terskelverdi på maksimalt tre glimt (Nivå A)


-----

## Relevante kilder
- https://noti.st/khawk27/8oOH4J/using-design-tokens-to-up-your-accessibility-game#sEDArrF