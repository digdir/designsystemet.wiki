## Generelle regler

- Komponentnavn skrives på engelsk med liten forbokstav, med mindre det er først i en setning. Eksempel: “bruk button når …”
- Ikke bruk kodeformatering rundt komponentnavn, med mindre det er snakk om React-komponenter.
- Attributter (props) skal alltid ha kode-formatering, f.eks `data-color`. (Liten forbokstav)
- HTML-elementer skal alltid skrives inni krokodilletegn i kode-formatering, f.eks `<a>`.
- Språk: 
   - Komponentdokumentsjonen skal finnes på både norske og engelske sider. 
   - 25% av komponentdokumentasjonen på de norske sidene skal være på nynorsk.  
   - På norske sider skal komponentnavn og attributter skrives på engelsk, mens øvrige beskrivelser og retningslinjer skrives på norsk. 
- Omtale av brukere: Vi omtaler brukerne i flertall (for eksempel brukere, brukerne, de). Da unngår vi bruk av hen/han/hun.

## Struktur på komponent-dokumentasjonen


```md
# H1 Navn på komponenten (Engelsk)
Ingressen skal si noe kort om hva komponenten er og hva den skal brukes til. Den skal fungere for innhold i tre faner. Ingressen må være kort slik at komponenten vises uten at du trenger scrolle. 
```

---

**FANE: OVERSIKT**

```md

<Story story="...." />

Bruk < Komponenten > når: 
- Punkt 1
- Punkt 2

Unngå < Komponenten > når: 
- Punkt 1
- Punkt 2

## H2 Eksempel
Oppsummering av de ulike eksemplene og variantene, hvis nødvendig.

### H3 Eksempel 1
 Ett avsnitt om dette eksempelet og når det skal brukes.
`[Eksempel]`

### H3 Eksempel 2
 Ett avsnitt om dette eksempelet og når det skal brukes.
`[Eksempel]`

## H2 Retningslinjer 
Generelt avsnitt om hva som er viktig å tenke på ved bruk av denne komponenten.

"Gjør dette" og "Ikke gjør dette"-eksempler der det er relevant, men pass på at det ikke blir gjentakelser fra eksemplene over.

## H3 Eventuelle underoverskrifter for retningslinjer 
...

## H2 Tekst  
Nødvendige avsnitt om hva du bør tenke på når det gjelder tekst, språk og formulering for komponenten. 

```


-----

**FANE: KODE** 

```md
<Story story="...." defaultOpen />

## Bruk
Hva bør du kjenne til når du bruker denne komponenten i HTML. 

## CSS variabler og data-attributter
Størrelser styres med [data-size](/no/fundamentals/code/sizes) og farger med [data-color](/no/fundamentals/code/colors). Komponenten vil arve nærmeste forelder med disse satt.

### CSS-variabler
Tabell...

### Data-attributter
Tabell...

## Eksempel

### Eksempel 1
Informasjon om dette eksempelet. Hva bør du vite om koden. 
`[Eksempel]`

### Eksempel 2
Informasjon om dette eksempelet. Hva bør du vite om koden. 
`[Eksempel]`

## React

```md
<Story />

Propstabell

### Ekstra logikk for .....
 React-spesifikke eksempler... 
`<Story story="..." language="react"/>`


```

----

**FANE: TILGJENGELIGHET**

Mal for tilgjengelighetsdokumentasjon (med WCAG-referanser)

## Dette må du sjekke selv

---

Hvis ...., skal .... Eksempel: ....

WCAG: [1.3.1 informasjon og relasjoner](https://www.uutilsynet.no/wcag-standarden/131-informasjon-og-relasjoner-niva/90)

--- 

Hvis ...., skal .... Eksempel: ....

WCAG: [1.3.1 informasjon og relasjoner](https://www.uutilsynet.no/wcag-standarden/131-informasjon-og-relasjoner-niva/90)

--- 

## Annen relevant informasjon
Dette kan være hva som helst som er relevant for den aktuelle komponenten. 

## Ressurser
- WCAG 2.1 Retningslinjer
- ARIA Authoring Practices
- Lenke til w3c mønster for tab hvis aktuelt (der står det om tastaturnavigasjon)


---
