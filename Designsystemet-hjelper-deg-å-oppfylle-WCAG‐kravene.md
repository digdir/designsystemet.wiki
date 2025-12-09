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

**1.4.3 Kontrast (minimum, Nivå AA)**\
Ved riktig bruk vil fargesystemet vårt hjelpe deg å oppfylle kontrastkravene.

**1.4.4 Endring av tekststørrelse (Nivå AA)**\
Designsystemet bruker design tokens for fontstørrelser i rem-format. Da unngår du statiske fontstørrelser som ikke skalerer.

**1.4.5 Bilder av tekst (Nivå AA)**\
Ikke relevant.

**1.4.10 Dynamisk tilpasning (Reflow) (Nivå AA)**\
Alle våre komponenter (unntatt Table) tilpasser seg reflow opp til 400% zoom.

**1.4.11 Kontrast for ikke-tekstlig innhold (Nivå AA)**\
Ved riktig bruk vil fargesystemet vårt hjelpe deg å oppfylle kontrastkravene.

**1.4.12 Tekstavstand (Nivå AA)**\
Alle våre komponenter oppfyller kravet.

**1.4.13 Pekerfølsomt innhold eller innhold ved tastaturfokus (Nivå AA)**\
Komponenten Tooltip er relevant her, og oppfyller kravet.

**2.1.1 Tastatur (Nivå A)
All funksjonalitet bygget på komponenter er mulig å nå ved hjelp av tastatur. På komponenter som ikke er basert på native HTML legger vi til rette for å følge spesifisering gjort av W3C for tastaturnavigasjon. [W3C Patterns](https://www.w3.org/WAI/ARIA/apg/patterns/)

**2.1.2 Ingen tastaturfeller (Nivå A)**\
Alle våre komponenter  oppfyller kravet.

**2.1.4 Hurtigtaster som består av ett tegn (Nivå A)**\
Ikke relevant.

**2.2.1 Justerbar hastighet (Nivå A)**\
Ikke relevant.

**2.4.1 Hoppe over blokker (Nivå A)**\
Komponenten Skip link hjelper deg å oppfylle kravet.

**2.4.2 Sidetitler (Nivå A)**\
Ikke relevant.

**2.4.3 Fokusrekkefølge (Nivå A)**\
Våre relevante komponenter oppfyller kravet.

**2.4.4 Formål med lenke (i kontekst, Nivå A)**\
Ikke relevant.

**2.4.5 Flere måter å navigere på (Nivå AA)**\
Ikke relevant.

**2.4.6 Overskrifter og ledetekster (Nivå AA)**\
Ikke relevant

**2.4.7 Synlig fokus (Nivå AA)**\
Våre komponenter oppfyller kravet.

**2.5.1 Pekerbevegelser (Nivå A)**\
Ikke relevant.

**2.5.2 Pekeravbrytelse (Nivå A)**\
Ikke relevant.

**2.5.3 Ledetekst i navn (Nivå A)**\
Ikke relevant.

**2.5.4 Bevegelsesaktivering (Nivå A)**\
Ikke relevant.

**3.1.1 Språk på siden (Nivå A)**\
Ikke relevant.

**3.1.2 Språk på deler av innhold (Nivå AA)**\
Ikke relevant.

**3.2.1 Fokus (Nivå A)**\
Ikke relevant.

**3.2.2 Inndata (Nivå A)**\
Ikke relevant.

**3.2.3 Konsekvent navigering (Nivå AA)**\
Ikke relevant.

**3.2.4 Konsekvent identifikasjon (Nivå A)**\
Ikke relevant.

**3.3.1 Identifikasjon av feil (Nivå A)**\
Ikke relevant.

**3.3.2 Ledetekster eller instruksjoner (Nivå A)**\
Våre relevante komponenter oppfyller kravet.

**3.3.3 Forslag ved feil (Nivå AA)**\
Ikke relevant.

**3.3.4 Forhindring av feil (juridiske feil, økonomiske feil, datafeil) (Nivå AA)**\
Ikke relevant.

**4.1.1 Parsing (oppdeling) (Nivå A)**\
Våre komponenter oppfyller kravet.
Kravet er foreslått tatt ut av WCAG 2.2. [Les mer om det på UUtilsynet](https://www.uutilsynet.no/fremtidig-regelverk/status-nyere-versjoner-av-wcag/1868#:~:text=Suksesskriterium%204.1.1%20Parsing%20(oppdeling)%20er%20ikke%20med%20i%20WCAG%202.2).\

**4.1.2 Navn, rolle, verdi (Nivå A)**\
Våre komponenter oppfyller kravet.

**4.1.3 Statusbeskjeder (Nivå AA)**\
`Textfield.Counter` oppfyller kravet.